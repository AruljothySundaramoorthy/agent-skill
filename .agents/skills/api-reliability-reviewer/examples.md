# API reliability reviewer examples

## Example 1 — retry table

**User:** Review the checkout POST client retries.

**Do:**

| Failure | Retry? | Why |
| --- | --- | --- |
| Connect timeout | Yes | No request reached the server |
| 429 | Yes, after `Retry-After` | Throttle; still idempotent only if key sent |
| 503 | Yes, with jitter, max 3 | Transient |
| 400 / 422 | No | Client payload will fail again |
| 409 | No | Conflict is application state |
| 200-class create without key, then 500 | No | May have created; retry can double-charge |

Fix: require `Idempotency-Key`, connect 200ms, total 2s, backoff + jitter, max 3.

## Example 2 — fake success

**User:** Handler returns HTTP 200 `{ "error": "nope" }`.

**Do:** Important. Clients and monitors treat 200 as success. Return 4xx/5xx with `{ code, message, correlationId }`.
