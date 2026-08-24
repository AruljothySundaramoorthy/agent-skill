# Testing strategist examples

## Example 1 — idempotent create

**User:** What should we test for idempotent order creation?

**Do:**

1. Risk: duplicate charge / duplicate row on retry.
2. Pyramid: one API/integration test with the same `Idempotency-Key` twice → one row, same response. Unit-test the key function only if it has real branching. Skip a second E2E of the same path.
3. Negative: second request with a different body and the same key is rejected or ignored per the contract.

## Example 2 — over-mocked unit test

**User:** Review `order.service.spec.ts`.

**Do:** Improvement: a test that mocks the repository and asserts `save` was called with a partial object tests the mock, not persistence. Replace with a test that hits the unique index / idempotency table.
