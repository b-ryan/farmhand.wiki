As of version 0.7.0, Farmhand supports scheduling jobs to run in the future.
There are two ways to do this.

To schedule a job to run at a specific time:

```clojure
(require '[farmhand.core :refer [run-at]])
(defn job [] "this is the job function")
(def ten-minutes-in-milliseconds (* 1000 60 10))
(def time-to-run-in-milliseconds (+ (System/currentTimeMillis) ten-minutes-in-milliseconds))
(run-at {:fn-var #'job} time-to-run-in-milliseconds)
```

Farmhand provides another function that can make scheduling easier in many
cases:

```clojure
(require '[farmhand.core :refer [run-in]])
(defn job [] "this is the job function")
;; Run the job in 10 minutes
(run-in {:fn-var #'job} 10 :minutes)
;; Or run it in 3 hours
(run-in {:fn-var #'job} 3 :hours)
;; The "unit" can be any of:
;;  :milliseconds
;;  :seconds
;;  :minutes
;;  :hours
;;  :days
```

That's it. Farmhand will run your job in roughly around when you scheduled it.
Note that Farmhand does its best to run scheduled jobs when you want them to,
but needs to balance that with not overloading Redis or the JVM. Currently it
does this by sleeping 15 seconds between each check for scheduled jobs.
