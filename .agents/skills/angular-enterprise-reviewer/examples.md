# Angular enterprise reviewer examples

## Example 1 — review a leak

**User:** Review `src/app/orders/order-list.component.ts` as a senior Angular architect.

**Do:**

```markdown
## Findings

### Critical
- **[order-list.component.ts:41]** Subscription never torn down
  Why it matters: the component can resubscribe on every visit and keep updating a destroyed view.
  Fix: `orders = toSignal(this.api.list(), { initialValue: [] })` or `takeUntilDestroyed()`.

### Important
- **[order-list.component.html:12]** No error or empty state
  Why it matters: a failed list looks like "no orders."
  Fix: `@if (error())` / `@else if (!orders().length)` / `@else` table.

### Improvement
- **[order-list.component.ts:18]** Default change detection
  Why it matters: OnPush matches the rest of the feature and avoids extra CD.
```

## Example 2 — implement without a new layer

**User:** Implement order detail by `:id` with signals.

**Do:** Reuse `OrdersService` if it exists. Create only the page + route. `order`, `loading`, `error` as signals. `@if` / `@for` in the template. Explain in one sentence: no NgRx because this is a single GET.
