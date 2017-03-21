This page details how Farmhand uses Redis, how data is expired, etc.

- [Keys](#keys)
- [Expirations](#expirations)

# Keys

Here is a quick rundown of all the keys that Farmmand will create in Redis and
what they do.

Here are the basic keys:

| key                       | type        | description                       |
|---------------------------|-------------|-----------------------------------|
| farmhand:completed        | sorted\_set | all successful jobs               |
| farmhand:dead             | sorted\_set | all failed jobs                   |
| farmhand:inflight         | sorted\_set | all "in progress" jobs            |
| farmhand:job:[job-id]     | hash        | job definition data (one per job) |
| farmhand:queues           | set         | all queues                        |
| farmhand:queue:[queue]    | list        | the queue (one per queue)         |
| farmhand:registries       | set         | all registries                    |
| farmhand:schedule:[queue] | sorted\_set | scheduled jobs                    |

# Expirations

Being that Farmhand uses Redis, an in-memory database, it's important to make
sure it doesn't use up all of the available memory. Currently, Farmhand deals
with this by setting a TTL on all `farmhand:job:[job-id]` keys of 60 days.
Additionally, data added to the "registries" (ie. the `sorted_set` keys above)
will be removed 60 days after the data was added.
