This page details how Farmhand uses Redis, how data is expired, etc.

- [Keys](#keys)
- [Expirations](#expirations)

# Keys

Here is a quick rundown of all the keys that Farmmand will create in Redis and
what they do.

Here are the basic keys:

| key                         | type        | description                  |
|-----------------------------|-------------|------------------------------|
| farmhand:job:[job-id]       | hash        | job definition (one per job) |
| farmhand:queues             | set         | all queues                   |
| farmhand:queue:[queue]      | list        | the queue (one per queue)    |
| farmhand:registry:completed | sorted\_set | all successful jobs          |
| farmhand:registry:dead      | sorted\_set | all failed jobs              |
| farmhand:registry:inflight  | sorted\_set | all "in progress" jobs       |
| farmhand:registry:scheduled | sorted\_set | all scheduled jobs           |

# Expirations

Being that Farmhand uses Redis, an in-memory database, it's important to make
sure it doesn't use up all of the available memory. Currently, Farmhand deals
with this by setting a TTL on all `farmhand:job:[job-id]` keys of 60 days.
Additionally, data added to the "registries" (ie. the `sorted_set` keys above)
will be removed 60 days after the data was added.
