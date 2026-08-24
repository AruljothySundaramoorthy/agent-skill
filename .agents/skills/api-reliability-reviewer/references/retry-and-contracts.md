# API retry and contract notes

## Retryable vs not

Retry only when the request is safe to send again **or** is explicitly idempotent, and the failure is transient.

**Usually retryable:** connect timeout, 408, 429 (after `Retry-After`), 502, 503, 504, reset connections.

**Usually not retryable:** 400, 401, 403, 404, 409, 422, most 4xx. 500 is unknown — retry only if the operation is idempotent; otherwise you may double-charge or double-create.

**Never retry blindly:** POST that creates a new entity without an `Idempotency-Key` (or natural key). Non-idempotent PATCH/PUT that is not specified as such.

Retries without: timeout < caller budget, exponential backoff + jitter, max attempts, and a correlation id, are a thundering-herd bug.

Timeouts: every outbound call has connect and total timeouts. A caller timeout must be **greater** than the sum of downstream attempts, or you retry on a live request.

Circuit breakers trip on a sustained error rate to a dependency, not on the first 500. They fail fast and recover with a probe. Do not wrap an in-process function call.

## Contracts

- Validate at the edge. Reject unknown required-breaking fields if the project already uses whitelist validation.
- Status codes mean one thing: 2xx success, 201 create, 204 no body, 400 validation, 401 unauthenticated, 403 authenticated-but-forbidden, 404 unknown resource, 409 conflict, 422 semantic rule, 429 throttle, 5xx our/dependency fault. Do not return 200 with `{ error }`.
- Error body: stable `code`, human `message`, `correlationId`. No stack traces or SQL.
- Pagination: cursor/keyset for large lists. Document `limit` max. Filters that cannot use an index are a performance handoff to `database-performance-reviewer`, not an excuse for `OFFSET 100000`.
- Versioning: additive change in place. Breaking change needs a version strategy the repo already uses (`Accept`, `/v2`, or header). Do not version because a field was renamed in discussion only.
- Writes: `Idempotency-Key` (or deterministic resource id) on create/payment/enqueue. Replay of the same key returns the original result.
- Authn/z belong here as contract behavior (401 vs 403, missing token). Attack-path analysis belongs to `application-security-reviewer`.
- Observability: request id on every response and log; RED metrics (rate, errors, duration) per route; not full payload logs.
