Here we discuss how to configure Farmhand, including Redis configuration and
tuning the number of workers.

- [Clojure](#clojure)
- [Environment Variables](#environment-variables)

# Clojure

The `start-server` function accepts an options map. These values have the
highest precedence, so they can be used to override environment variables.

```clojure
(start-server
  {:redis {:uri "redis://example.com?password=foobar"
           ;; OR
           :host "example.com"
           :port 6379
           :timeout 2000
           :password "foobar"
           :database 0}

  ;; See the docs on "Queues" for more details. The default for :queues is
  ;; [{:name "default"}]
  :queues [{:name "queue-A"
            :weight 2   ;; defaults to 1
            :priority 2 ;; defaults to 1
            }]

  :num-workers 4 ;; defaults to 2
  })
```

# Environment Variables

There are also a number of environment variables available. These values take
the lowest precedence.

- `FARMHAND_REDIS_URI` - Eg. `redis://localhost?password=foobar`
- `FARMHAND_QUEUES_EDN` - An EDN map defining your queues. This variable
  ends up looking just like if you had passed the data within Clojure:

  ```bash
  export FARMHAND_QUEUES_EDN='[{:name "A"} {:name "B"}]'
  ```

- `FARMHAND_NUM_WORKERS` - Eg. `4`
