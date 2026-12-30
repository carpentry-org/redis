# redis

A Redis client library for Carp, supporting Redis 7.x.

## Installation

```clojure
(load "git@github.com:carpentry-org/redis@0.4.0")
```

## Usage

```clojure
(load "redis.carp")

(defn main []
  (match (Redis.open "127.0.0.1")
    (Result.Success r)
      (do
        (println* &(Redis.ping &r))
        (println* &(Redis.set &r @"key" @"value"))
        (println* &(Redis.get &r @"key"))

        ; list operations return nested RESP arrays
        (println* &(Redis.rpush &r @"mylist" @"a"))
        (println* &(Redis.rpush &r @"mylist" @"b"))
        (println* &(Redis.lrange &r @"mylist" @"0" @"-1"))

        ; the members of a sorted set are ordered by score
        (println* &(Redis.zadd &r @"scores" @"20" @"bob"))
        (println* &(Redis.zadd &r @"scores" @"10" @"alice"))
        (println* &(Redis.zrange &r @"scores" @"0" @"-1"))

        ; pattern match on responses
        (match (Redis.get &r @"key")
          (Result.Success resp)
            (match resp
              (RESP.Str s) (println* "got: " &s)
              (RESP.Null) (println* "key not found")
              _ (println* "unexpected type"))
          (Result.Error e) (println* "error: " &e))

        (Redis.close r))
    (Result.Error err) (IO.errorln &err)))
```

The library provides thin wrappers around all standard Redis commands through
7.2, so you can call them directly (e.g. `Redis.get`, `Redis.hset`,
`Redis.lrange`). Fixed words of a command, such as `STREAMS`, are passed like
any other argument: `(Redis.xread &r @"STREAMS" @"events" @"0")`. For commands
with complex or variadic arguments, use `Redis.call` directly:

```clojure
(Redis.call &r @"SET"
            &[(to-redis @"key") (to-redis @"value") (to-redis @"EX") (to-redis 60)])
```

The RESP type supports recursive arrays via `Box`, so nested structures
(e.g. from `XRANGE` or `COMMAND`) are decoded faithfully.

`RESP.Integer` carries a signed 64-bit `Long`. Use `l`-suffixed literals when
constructing it, for example `(RESP.Integer 42l)`. Both `Int` and `Long`
implement `to-redis`. As command arguments they are sent as bulk strings, e.g.
`(Redis.expire &r @"key" 300)`. Integer replies outside the signed 64-bit range
are rejected. Pub/sub subscription counts remain `Int` and reject larger values.

Socket reads retain their position within partial arrays and bulk strings.
Each complete reply is decoded once, including when a large array spans many
reads.

### Timeouts and late replies

`Redis.open` and `Redis.open-on` set no timeout: a server that never answers
blocks the program. `Redis.open-with-timeout` takes a limit in seconds for the
connect and for every later wait for data. `Redis.set-timeout` changes the
second part on an open connection, for example for a `BLPOP` that waits longer.

A command that times out may still run, and its reply can still arrive. Until
that reply is read, the connection sends no further commands and returns an
`Error` for each, because they would get the wrong reply. The simple way out is
to close it and open a new one. Do not leave the old one open: a `BLPOP` that
timed out still takes the next job from its queue.

```clojure
(defn main []
  (while true
    (match (Redis.open-with-timeout "127.0.0.1" 6379 5)
      (Result.Error e) (do (IO.errorln &e) (System.sleep-seconds 1))
      (Result.Success r)
        (let-do [ok true]
          (while-do ok
            (match (Redis.incr &r @"beats")
              (Result.Success reply) (println* &reply)
              (Result.Error e) (do (IO.errorln &e) (set! ok false)))
            (System.sleep-seconds 1))
          (Redis.close r)))))
```

If the late reply matters, read it and go on with the same connection. It can be
a job that `LPOP` or `BLPOP` has already taken from a queue. A pipeline or a
transaction can leave several:

```clojure
(let-do [ok true]
  (while-do (and ok (> @(Redis.owed &r) 0))
    (match (Redis.read &r)
      (Result.Success reply) (println* &reply)
      (Result.Error e) (do (IO.errorln &e) (set! ok false)))))
```

After an error, close the connection. If a command went out only in part, its
reply never comes and nothing more can be sent.

After a timeout, `Redis.send` still sends, and the `Redis.read` after it returns
the late reply of the command before. For a single command use `Redis.call`.

### Transactions

`with-transaction` wraps commands in `MULTI`/`EXEC` and sends the whole thing in
one round trip. It returns a `TransactionResult`, because a transaction has
three outcomes a caller has to tell apart:

```clojure
(match (with-transaction &r
         (incr @"visits")
         (hset @"user:1" @"seen" @"now"))
  (Result.Success (TransactionResult.Executed replies))
    (println* "ran " (Array.length &replies) " commands")
  (Result.Success (TransactionResult.Aborted))
    (println* "a watched key changed, nothing ran")
  (Result.Success (TransactionResult.QueueFailed errs))
    (println* "rejected before EXEC: "
              (QueueError.message (Array.unsafe-nth &errs 0)))
  (Result.Error e) (IO.errorln &e))
```

`Executed` carries one reply per command, in order. Redis does not roll back a
command that fails at runtime, so a `WRONGTYPE` shows up as a `RESP.Err` element
inside `Executed` rather than aborting anything.

`QueueFailed` is the other error: the server refused a command outright — an
unknown name, the wrong number of arguments — and ran none of them. Each
`QueueError` says which command by index and what the server said.

#### Optimistic locking

`Aborted` is what makes `WATCH` useful. Watch the keys you are about to read,
read them, then run the transaction: if anything else touched a watched key in
between, Redis aborts and you try again with fresh values.

```clojure
(defn transfer [r from to amount]
  (let-do [done false]
    (while-do (not done)
      (ignore (Redis.watch r @from))
      (match (Redis.get r @from)
        (Result.Success (RESP.Str balance))
          (if (< (Maybe.from (Int.from-string &balance) 0) amount)
            (do (ignore (Redis.unwatch r)) (set! done true))
            (match (with-transaction r
                     (decrby @from (Int.str amount))
                     (incrby @to (Int.str amount)))
              (Result.Success (TransactionResult.Aborted)) ()
              _ (set! done true)))
        _ (do (ignore (Redis.unwatch r)) (set! done true))))))
```

Only `Aborted` retries — an `Error` or a `QueueFailed` will not fix itself by
looping. For an explicit accumulator instead of the macro, build a
`RedisPipeline` and hand it to `Redis.transaction-exec`.

### Pub/sub

After subscribing you can receive the stream of pushed messages with
`Redis.next-message`, which decodes each reply into a typed `PubSubMessage`:

```clojure
(match (Redis.subscribe &r @"news")
  (Result.Success _)
    (match (Redis.next-message &r)
      (Result.Success msg)
        (match msg
          (PubSubMessage.Message channel payload)
            (println* "got " &payload " on " &channel)
          (PubSubMessage.Subscribe channel count)
            (println* "subscribed to " &channel)
          _ (println* "other pub/sub reply"))
      (Result.Error e) (IO.errorln &e))
  (Result.Error e) (IO.errorln &e))
```

`PubSubMessage` covers `Message`, `PMessage` (pattern subscriptions), and the
`Subscribe`/`Unsubscribe`/`PSubscribe`/`PUnsubscribe` confirmations. To keep
processing messages in a loop, hand `Redis.listen` a callback — it runs until
the connection errors out. With a timeout, `Redis.next-message` returns the
`Error` “Resource temporarily unavailable” when no message arrives in time and
can be called again, but `Redis.listen` ends.

A subscribed connection can still subscribe, unsubscribe and `PING`. Messages
that arrive before the reply are kept for `Redis.next-message`. Redis confirms
every channel of a `SUBSCRIBE` or `UNSUBSCRIBE`: the call returns the first
confirmation, and `Redis.next-message` the others. To see where they end, the
library sends a `PING` after such a command and drops the answer. This works with
`Redis.call` and the wrappers, not with `Redis.send`, pipelines or transactions.

Full API documentation lives [here](https://veitheller.de/redis).

More examples are in the [`examples`](./examples) directory.

<hr/>

Have fun!
