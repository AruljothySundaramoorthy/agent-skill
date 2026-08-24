# System design architect examples

## Example 1 — URL shortener

**User:** Design a URL shortener for 10k writes/s and 100k reads/s.

**Do:**

1. Requirements: write 10k/s, read 100k/s (given). Read-your-writes for creator (given). p99 redirect 50ms (given). Consistency for others: assumption = eventual OK after a few seconds.
2. Baseline: one HTTP service, one primary DB (key = short code, value = URL), cache in front of redirects.
3. Scale path: cache miss storm / primary CPU on reads → more cache + read replicas. Write QPS saturates primary → partition on short-code hash. Not "split into 8 microservices."
4. Rejected: Kafka on day one (no async fan-out required).

## Example 2 — do not split the monolith yet

**User:** 800 QPS on one Postgres. Should we go microservices?

**Do:** No. 800 QPS is usually one well-indexed primary. Next change is whatever the dashboard shows: if p99 is DB time, add the missing index or a replica; if app CPU, add instances behind the load balancer.
