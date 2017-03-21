In version 0.7.0, Farmhand added the ability to automatically retry jobs when
they fail. In addition, the retry mechanism is fully customizable.

- [Triggering Retries](#triggering-retries)
- [Customizing Backoff Strategy](#customizing-backoff-strategy)
- [Implementing your Own Retry Strategy](#implementing-your-own-retry-strategy)

# Triggering Retries

Getting your jobs to automatically retry is easy:

```clojure
(require '[farmhand.core :refer [enqueue]])
(defn job [] "the job function")
;; This is the normal way to enqueue (no retries):
(enqueue {:fn-var #'job})
;; This is how you run with auto retries instead:
(enqueue {:fn-var #'job :retry {:strategy "backoff"}})
```

When your job throws an exception, it will be retried in about 1 hour. The
next retry will be in about 2 hours, then 4 hours, then 8, etc. After 8
attempts (10 days) the job will be marked as failed.

# Customizing Backoff Strategy

As alluded to above, the "backoff" retry strategy uses an exponential backoff
strategy for retries. For each attempt N, the job will next run in `2^N` hours.

For example, the first time the job fails, N=0 so the job will run again in
`2^0 = 1` hour.

There are several options you can give to customize this. Here is what your
`enqueue` call would look like using all the default options:

```
(enqueue {:fn-var #'job :retry {:strategy "backoff"
                                :max-attempts 8
                                :coefficient 1
                                :delay-unit :hours})
```

`:max-attempts` is pretty obvious - it's the total number of times the job may
run before being considered a failure.

`:coefficient` is multiplied to `2^N` when determining when to
schedule the next attempt. For example, if you made your `:coefficient` 3,
instead of jobs running in 1 hour, then 2 hours, then 4 hours, etc. the jobs
would run in `1*3 = 3` hours, then `2*3 = 6` hours, then `4*3 = 12` hours, etc.

`:delay-unit` determines the time unit applied to `2^N`. This can be any unit
accepted by the `farmhand.core/run-in` function. See [[Scheduling]] for
details.
