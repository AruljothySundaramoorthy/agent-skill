# Production debugger examples

## Example 1 — no cause until evidence

**User:** Checkout p99 jumped from 200ms to 8s after the 14:20 deploy. 12% time out.

**Do:**

```markdown
## Symptoms
p99 8s, timeouts ~12% on checkout POST after 14:20.

## Impact
Checkout path; % of requests given; revenue unknown.

## Timeline
14:20 deploy (SHA unknown). Last good: before that deploy.

## Evidence
Unknown — need deploy SHA, one `request_id` from a timeout, and payment/DB p99 at 14:20–now.

## Hypotheses
- H1: new code added a sync downstream call without timeout — test: trace one slow request — expected: span ≥ 8s on that hop
- H2: pool exhaustion — test: `conn_in_use` / wait count vs baseline

## Root Cause
Unknown — need the trace or pool graph.

## Fix
Do not patch until H1 or H2 is confirmed. Rollback is the mitigation if impact is high.

## Prevention
Timeout + SLO burn alert on checkout POST (after cause is known).
```

## Example 2 — intermittent without CPU

**User:** Intermittent 500s on `GET /orders/:id`, CPU flat.

**Do:** Do not guess "memory leak." Ask for error rate, the exception name on one correlation id, and DB wait/locks. CPU-flat + 500s often means a dependency or pool, not app compute.
