# NestJS production reviewer examples

## Example 1 — missing validation and a floating promise

**User:** Review `src/orders/orders.controller.ts`.

**Do:**

```markdown
### Critical
- **[orders.controller.ts:28]** `create(@Body() body: any)` with no DTO
  What is wrong: unvalidated payload reaches persistence.
  Why it matters: malformed or extra fields can write garbage or overwrite columns.
  How to fix it: `CreateOrderDto` + global `ValidationPipe({ whitelist: true, forbidNonWhitelisted: true, transform: true })`.

### Important
- **[orders.service.ts:55]** `this.events.emit(...)` not awaited and not caught
  What is wrong: a rejected emit becomes an unhandled rejection.
  Why it matters: process can crash or lose the event with no request-id log.
  How to fix it: `await` in the request path, or background with `.catch` + logger and the request id.
```

## Example 2 — implement a worker

**User:** Implement an order-paid consumer.

**Do:** Put it in `OrdersModule` (or the existing worker module). Inject the existing service. Stop the consumer in `onModuleDestroy`. Do not add a generic `BaseWorker` class for one consumer.
