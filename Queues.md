Aside from being able to read jobs from multiple queues within a Farmhand
server, Farmhand also supports giving each of those queues a `weight` and/or a
`priority`. Let's dig into what that means and how you can use it.

- [Weights](#weights)
- [Priorities](#priorities)
- [Examples](#examples)

# Weights

Weights define how frequently one queue will be checked for jobs relative to
another. For example, when queue A has a weight of 2 and queue B has a weight
of 1, queue A will be checked for jobs twice as often as queue B.

# Priorities

Queue priority can be used to give precedence to one queue over another. When
queue A has a priority that is greater than queue B, queue A will **always** be
checked for jobs before queue B is checked.

# Examples

Below are examples of queue configurations and how they are treated. Each of
the examples is a vector of queue definitions. Remember that these definitions
are provided to farmhand using `(start-server {:queues [...]})`.

```clojure
;; The following all treat queues A, B, and C the same:
[{:name "A"} {:name "B"} {:name "C"}]
[{:name "A"} {:name "B" :weight 1} {:name "C" :priority 1}]

;; Always check queue B before A:
[{:name "A"} {:name "B" :priority 2}]
[{:name "A" :priority 2} {:name "B" :priority 3}]

;; Always check B and C first AND check C twice as often as B:
[{:name "A"} {:name "B" :priority 2} {:name "C" :priority 2 :weight 2}]
```
