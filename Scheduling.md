As of version 0.7.0, Farmhand supports scheduling jobs to run in the future.
There are two ways to do this.

**Warning** Farmhand will run your job roughly around when you schedule it.
The code needs to balance precision with not overloading Redis or the JVM,
so it's not an exact science. Currently your job may run as much as 15 seconds
after the after the actual time it was scheduled. Suggestions on how to
improve this are welcome!

See these sections on the different ways to schedule your job:

- [Relative to Now](#relative-to-now)
- [Exact Time](#exact-time)

# Relative to Now

Probably the most common way to schedule jobs is to ask for the job to be run
at some relative to "now." You might want the job to run in 1 minute or 2
hours, for example. This code shows how that works:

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

Note that while `:milliseconds` and `:seconds` are options, Farmhand does not
guarantee the job to run at that exact time (see notes at the top of this
page).

# Exact Time

To schedule a job to run at a specific time, you need to provide a timestamp in
milliseconds. But, see the notes at the top of this page - despite accepting
the time in milliseconds, Farmhand makes no guarantee to run at the exact time
given.

```clojure
(require '[farmhand.core :refer [run-at]])
(defn job [] "this is the job function")
(def ten-minutes-in-milliseconds (* 1000 60 10))
(def time-to-run-in-milliseconds (+ (System/currentTimeMillis) ten-minutes-in-milliseconds))
(run-at {:fn-var #'job} time-to-run-in-milliseconds)
```
