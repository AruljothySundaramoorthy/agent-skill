# Database performance reviewer examples

## Example 1 — index tied to a query

**User:** `SELECT * FROM orders WHERE customer_id = $1 ORDER BY created_at DESC LIMIT 20` is 900ms. Seq scan, 2.1M rows.

**Do:**

```markdown
## Evidence
- Seq scan on `orders`, 2.1M rows, sort, then limit 20. Frequency: list endpoint.

## Findings
### Important
- **[orders list]** Missing supporting index
  What is wrong: every list sorts the table.
  Why it matters: p99 grows with table size.
  How to fix it: `CREATE INDEX CONCURRENTLY orders_customer_created_idx ON orders (customer_id, created_at DESC);`
  Query this helps: the customer order list above (equality + order + limit).
```

Do not also add `(status)` or `(created_at)` "while we are here."

## Example 2 — no index without a query

**User:** Add indexes to speed up the database.

**Do:** Ask which query and for `EXPLAIN ANALYZE`. Do not emit a list of speculative indexes.
