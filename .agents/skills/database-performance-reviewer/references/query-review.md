# Database query review notes

Evidence first: the query text, frequency, row estimates, and a plan. Optimization without a plan is a guess.

## Indexes

State all three before recommending an index:

1. The query (predicates, sort, join keys)
2. Selectivity of the leading column
3. Write cost (insert/update/delete rate on that table)

Composite index column order: equality filters first, then range, then `ORDER BY`. An index that does not match a real query is a write tax.

Do not add an index for a one-off admin query. Covering indexes only when the hot query is proven and the extra columns are stable.

## Query shapes

- N+1: one query per parent row in a request path. Fix with a join, `IN`/`ANY`, or a dataloader — not a cache by default.
- Pagination: keyset (`WHERE (created_at, id) < ($t, $id) ORDER BY created_at DESC, id DESC LIMIT n`) on large/hot lists. `OFFSET` is Important on growing tables.
- Joins: filter early, join on keys that are indexed, watch row explosion. Nested-loop vs hash is a plan question, not a style question.
- `SELECT *` on wide tables in list endpoints is a finding when payloads or IO show it.

## Transactions, locks, pools

- Transaction scope = the rows that must commit together. No HTTP/network calls inside a transaction.
- Isolation: default to what the app already uses. Recommend `REPEATABLE READ`/`SERIALIZABLE` only for a named race (lost update, write skew) and show the conflicting statements.
- Pool size must fit `connections ≈ instances × pool` under the database `max_connections`. Leaked clients and missing timeouts are Critical.
- Deadlocks: name the lock order. Fix by consistent lock ordering or a narrower transaction, not "retry everything."

## Model and scale

- Normalize until a measured query cannot meet latency; denormalize that read model only, with an explicit update path.
- Duplication without an owner or invalidation rule is a correctness bug.
- Partition/shard when a single node cannot hold the working set or the write QPS — say which. Do not partition a 20 GB OLTP database "for scale."
- Cache: name key, TTL, and invalidation. Cache is not a substitute for a missing index on a write-through read.

## Store-specific

- PostgreSQL/MySQL: `EXPLAIN ANALYZE`, seq scan vs index, rows vs actual, sort/spill, `work_mem`.
- MongoDB: compound index prefix, `explain`, unbounded `find`, collection scans, hot shard keys.
- DynamoDB: access patterns and PK/SK first. Hot partition = low-cardinality key under load. A GSI is a new query path with its own consistency and cost — justify it like an index.
