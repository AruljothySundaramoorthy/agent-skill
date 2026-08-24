# Kafka delivery and topic notes

## Delivery semantics (state these trade-offs every time)

**At-most-once.** Commit/ack before the side effect, or fire-and-forget produce. Some events disappear under failure. Use only when loss is cheaper than a duplicate (metrics, optional notifications). Lowest complexity.

**At-least-once.** Side effect, then commit. Producer retries + consumer redelivery. Duplicates are normal. Default for business events. Requires an idempotency key on the effect (order id + event id, conditional write, inbox/outbox).

**Effectively-once processing.** At-least-once delivery plus a deduped, transactional side effect so retries do not change business state twice. Kafka transactions / EOS can give atomic produce+commit across topics. They do not make an HTTP call, email, or payment exactly-once. If the side effect is outside Kafka, you still need idempotency.

Do not write "exactly-once" unless you mean Kafka EOS between topics/tables that actually participate in the transaction. Call the business outcome **effectively-once**.

## Topics, keys, consumers

- Topic = one stream of one fact type (or a small, versioned family). Do not use one "events" topic for unrelated aggregates unless the repo already does.
- Partition key = the entity whose order you need (e.g. `accountId`). `null` keys = no per-entity order. Changing a key scheme reorders history.
- Partition count ≥ max desired consumer parallelism for that group. More partitions ≠ more safety. Ordering is per partition only.
- One consumer group per independent subscription. Two groups = two deliveries. Sharing a group across unrelated apps steals partitions.

## Failure, schema, ops

- Retries: bounded, with backoff, on retryable errors only. After N failures, poison → DLQ with the original payload, headers, and error. Do not block a partition forever on one bad record unless you explicitly choose stop-the-world.
- Idempotency: store `eventId` (or payload hash) with a uniqueness constraint before applying the mutation. Duplicate Kafka messages are not a producer bug; they are the model.
- Schema: additive optional fields first (forward compatible). Rename/remove is a new version + dual-read window. Replay + incompatible schema is a production incident.
- Retention must exceed the longest replay you have promised. Compaction for tables of current state; time retention for facts.
- Lag is a backlog of time/offset, not "Kafka is slow." Alert on lag age and DLQ depth, not only on CPU.

If you cannot name the idempotency key, you do not have effectively-once processing.
