Here we discuss how to configure Farmhand, including Redis configuration and
tuning the number of workers.

Farmhand supports a few ways of configuring your server.

- [Redis](#redis)
  - [Clojure](#clojure)
  - [Environment Variables](#environment-variables)
- [Queues](#queues)
  - [Clojure](#clojure-1)
  - [Environment Variables](#environment-variables-1)
- [Workers](#workers)
  - [Clojure](#clojure-2)
  - [Environment Variables](#environment-variables-2)

# Redis

## Clojure

You can also configure Redis when you call `start-server` like this:

```clojure
(start-server {:redis {:uri "redis://example.com?password=foobar"}})

;; or

(start-server {:redis {:host "example.com"
                       :port 6379
                       :timeout 2000
                       :password "foobar"
                       :database 0}})
```

## Environment Variables

The following environment variables are available to configure Redis:

- `FARMHAND_REDIS_URI`

# Queues

This section describes how you can define your queues when you start a server.
There are more details on what all this means in [[Queues]].

By default, Farmhand reads jobs from a queue called `default`.

## Clojure

```clojure
(start-server {:queues [{:name "queue-1" :priority 1}
                        {:name "queue-2" :priority 2}
                        {:name "queue-3" :priority 2 :weight 2}]})
```

## Environment Variables

- `FARMHAND_QUEUES_EDN` - An EDN map defining your queues. This variable
  ends up looking just like if you had passed the data within Clojure:

  ```
  export FARMHAND_QUEUES_EDN='[{:name "A"} {:name "B"}]'
  ```

# Workers

You can tune the number of workers a Farmhand server uses. The default is 2.

## Clojure

```clojure
(start-server {:num-workers 4})
```

## Environment Variables

- `FARMHAND_NUM_WORKERS`
