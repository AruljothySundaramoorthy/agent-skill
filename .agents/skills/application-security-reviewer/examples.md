# Application security reviewer examples

## Example 1 — object-level auth

**User:** Security-review `GET /orders/:id`.

**Do:**

```markdown
### High
- **[orders.service.ts:22]** `findById(id)` with no owner check
  Attack path: any logged-in caller who can guess or enumerate an order id reads another tenant's order.
  Why it matters: cross-tenant data exposure.
  Fix: `findFirst({ where: { id, tenantId: ctx.tenantId } })` and 404 if missing.
```

No sample exploit request beyond naming the condition.

## Example 2 — not a finding

**User:** Flag JWT usage as insecure.

**Do:** If the app verifies signature, `aud`/`iss`, and short `exp` with the existing JWKS helper, do not invent a Critical. Ask where tokens are stored only if XSS or logging is in scope.
