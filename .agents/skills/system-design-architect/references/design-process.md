# System design process notes

Capacity first. A design that cannot survive a back-of-the-envelope is not ready.

## Requirements that change the design

- Traffic: peak QPS, not average. Payload size. Fan-out per request.
- Volume: working set vs cold data. Growth per day. Retention.
- R/W ratio: read-heavy invites cache; write-heavy invites append/queue/partition.
- Latency: p99, not "fast." User-facing vs async.
- Consistency: "read-your-writes" for the actor vs globally linearizable. Most products are not the latter.

If the user did not give these, infer a conservative range and say so.

## Simplest architecture that works

Default: one application, one primary database, object storage for blobs, a load balancer. Module boundaries inside the app are not microservices.

Add a piece only when a requirement or a named bottleneck demands it:

| Pressure | Next change | Not this |
| --- | --- | --- |
| Read QPS saturates primary | Cache (explicit TTL/invalidation) or read replicas | New microservice |
| Write spikes or slow side effects | Queue + workers, idempotent consumers | Sync fan-out of HTTP calls |
| Blobs in the database | Object storage + CDN | Bigger DB |
| Cross-region or huge working set | Partition/shard on a real key | Premature sharding on day one |
| Independent deploy/scale/failure domain | Extract that one boundary | "Break everything into services" |
| Search / feed / analytics ≠ OLTP | Separate store or stream | More indexes on the primary forever |

Do not start with Kafka, service mesh, or CQRS unless an NFR forces that complexity.

## Data and correctness

- Choose the store from access patterns: relational for multi-row transactions and ad-hoc constraints; key-value/document for known key lookups at high QPS; search/analytics engines for those queries only.
- Schema: primary key and query predicates first, then indexes that match them. Unused indexes tax writes.
- Cache: name the key, TTL, stampede behavior, and what happens on cache inconsistency. If you cannot name the invalidation rule, do not cache that object.
- Queues vs streams: queues for work to be done once; streams when multiple consumers need history or replay.
- Retries without idempotency create duplicate charges, duplicate notifications, and corrupted counters. State the idempotency key.

## Boundaries, failure, ops

- Service boundaries follow data ownership and change rate, not team fashion. Two services sharing a database are still a monolith with extra failure modes.
- Load balancer and horizontal scale of stateless app instances come before splitting the domain.
- Say what is lost if the DB, cache, or queue is down. "Everything 500s" is acceptable only if named.
- Monitor the NFRs: latency histogram, error ratio, saturation (CPU, pool, queue depth, disk), and business SLIs.

When asked to "scale it," name the first bottleneck, the metric that proves it, and the smallest change that moves that metric.
