Here we discuss how to configure Farmhand, including Redis configuration and
tuning the number of workers.

- [Environment Variables](#environment-variables)
- [Classpath File](#classpath-file)
- [Clojure](#clojure)

# Environment Variables

The first way to configure Farmhand is through environment variables. The
following variables can be set:

- `FARMHAND_REDIS_URI` - Eg. `redis://localhost?password=foobar`
- `FARMHAND_REDIS_HOST`
- `FARMHAND_REDIS_PORT`
- `FARMHAND_REDIS_PASSWORD`
- `FARMHAND_REDIS_DATABASE` - Eg. `0`
- `FARMHAND_REDIS_PREFIX` - Eg. `custom-redis-prefix:`
- `FARMHAND_QUEUES_EDN` - An EDN map defining your queues. This variable
  ends up looking just like if you had passed the data within Clojure:

  ```bash
  export FARMHAND_QUEUES_EDN='[{:name "A"} {:name "B"}]'
  ```

  See [[Queues]] for more information on configuring queues.
- `FARMHAND_NUM_WORKERS` - Eg. `4`

# Classpath File

The second way to configure Farmhand is for there to be a file on the classpath
called `farmhand/config.edn`. These values will override any values set by
environment variables. The contents of this file look just like the options map
when you configure Farmhand via [Clojure](#clojure). See below for more
details.

# Clojure

The final way to configure Farmhand is to give an options map to the
`farmhand.core/start-server` function. These values have the highest
precedence, so they can be used to override any values set via environment
variables or the classpath file.

```clojure
(start-server
  {:redis {:uri "redis://example.com?password=foobar"
           ;; OR
           :host "example.com"
           :port 6379
           :timeout-ms 2000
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
