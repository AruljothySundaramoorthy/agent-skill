# Kafka event-driven architect examples

## Example 1 — delivery trade-off

**User:** Design order-events. Payments must not double-charge. Preserve order per account.

**Do:**

- Topic `order-events`, key `accountId` (order per account = per partition).
- At-most-once: rejected — lost payment events are worse than duplicates.
- At-least-once: chosen for produce + consume. Duplicates expected.
- Effectively-once: unique `(paymentIntentId)` or `eventId` at the payment writer. Kafka transactions do **not** make the payment HTTP call exactly-once.

## Example 2 — poison message

**User:** Consumer lag growing; one bad payload loops forever.

**Do:** Stop infinite retry on `JsonParseException`. After N attempts, publish to DLQ with headers and commit the offset. Alert on DLQ depth. Extra partitions do not skip a stuck key if the poison stays in that partition and the handler never commits.
