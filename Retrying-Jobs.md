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
(enqueue {:fn-var #'job :retry {:strategy :backoff}})
```

When your job throws an exception, it will be retried in about 1 hour. The
next retry will be in about 2 hours, then 4 hours, then 8, etc. After 8
attempts (10 days) the job will be marked as failed.

# Customizing Backoff Strategy

As alluded to above, the `:backoff` retry strategy uses an exponential backoff
strategy for retries. For each attempt N, the job will next run in `2^N` hours.

For example, the first time the job fails, `N=0` so the job will run again in
`2^0 = 1` hour.

There are several options you can give to customize this. Here is what your
`enqueue` call would look like using all the default options:

```clojure
(enqueue {:fn-var #'job :retry {:strategy :backoff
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

# Implementing your Own Retry Strategy

If you need a more customized retry strategy, you can get it by implementing
your own strategy. Farmhand uses a multimethod based on the `:strategy` key in
the `:retry` map of the job. Here's what it looks like to make your own:

```clojure
(require '[farmhand.retry :as retry])

;; Your multimethod needs to modify the job by updating the `[:retry :state]` path.
;; In particular, you must set the :delay-time and :delay-unit keys.
;; These keys are what determines when the next retry will happen.

;; For example, the below strategy would cause jobs to retry in 10 hours,
;; *forever*
(defmethod retry/update-job :retry-10-hours-forever
  [job]
  (assoc-in job [:retry :state] {:delay-time 10
                                 :delay-unit :hours}))

;; You can also set your own keys in the retry map in order to maintain
;; internal state. So let's say you wanted to keep count of the number of
;; failures
(defmethod retry/update-job :retry-forever-with-counter
  [job]
  (let [num-failures (inc (get-in job [:retry :state :num-failures] 0))]
    (assoc-in job [:retry :state] {:num-failures num-failures
                                   :delay-time 10
                                   :delay-unit :hours})))

;; Now obviously you probably don't want jobs to retry forever. The way you
;; stop retrying is to set [:retry :state] to nil when you're done. So let's
;; say you wanted to retry up to 10 times
(defmethod retry/update-job :retry-10-times
  [job]
  (let [num-failures (inc (get-in job [:retry :state :num-failures] 0))]
    (assoc-in job [:retry :state]
      (when (< num-failures 10)
        {:num-failures num-failures
         :delay-time 10
         :delay-unit :hours}))))
```

Now you can use that retry by simply using the strategy's name in your
`enqueue` call:

```clojure
(require '[farmhand.core :refer [enqueue]])
(enqueue {:fn-var #'job :retry {:strategy :retry-10-times}})
```
