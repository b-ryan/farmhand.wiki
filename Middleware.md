The way Farmhand processes jobs can be customized through the use of
middleware. If you have used [Ring](https://github.com/ring-clojure/ring)
before you are probably already familiar with the idea.

- [Example](#example)
- [Built In Middleware](#built-in-middleware)

# Example

Let's start with an example. The below creates a middleware function that will
log how long each job takes to process:

```clojure
(ns my.ns
  (:require [clojure.tools.logging :as log]
            [farmhand.core :as farmhand]
            [farmhand.handler :refer [default-handler]]))

(defn wrap-timer
  [handler] ;; middleware functions always take one argument - a function.
  ;; Now return a new function
  (fn my-middleware ;; giving your function a name helps with debugging
    [request]       ;; This function always takes one argument - the "request".
    (let [start (System/currentTimeMillis)
          response (handler request) ;; Processes the job
          end (System/currentTimeMillis)]
      (log/infof "Job took %d milliseconds." (- end start))
      ;; Make sure to return the response
      response)))

(def handler (wrap-timer default-handler))

(farmhand/start-server {:handler handler})
;; Now all jobs will log their duration
```

# Built In Middleware

The entire job processing is customizable through middleware. The
`default-handler` function in the
[handler](https://github.com/b-ryan/farmhand/blob/master/src/farmhand/handler.clj)
namespace puts together the basic functionality needed to handle jobs. But you
are free make your own handler from scratch or by using the middleware in that
namespace.

For example, let's say you are masochistic and want to have the processing
function sleep for 5 seconds before saving it as completed or failed in Redis.
In Farmhand version 0.6.0, the `default-handler` is defined as:

```clojure
(def default-handler (-> handler
                         wrap-exception-handler
                         wrap-fetch-job
                         wrap-mark-in-progress
                         wrap-handle-response))
```

You can re-implement this handler and put your sleep middleware in there before
`wrap-handle-response`:

```clojure
(defn wrap-sleep
  [handler]
  (fn sleeper [request]
    (let [response (handler request)]
      (Thread/sleep 5000)
      response)))

(require '[farmhand.handler :refer :all])

(def my-handler (-> handler
                    wrap-exception-handler
                    wrap-fetch-job
                    wrap-mark-in-progress
                    wrap-sleep
                    wrap-handle-response))
```
