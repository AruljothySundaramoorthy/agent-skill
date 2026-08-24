# Observability engineer examples

## Example 1 — checkout SLI

**User:** Propose SLIs/SLOs and alerts for checkout.

**Do:**

1. Questions: is checkout succeeding? how slow? which dependency?
2. Logs: `request_id`, route, status, `duration_ms`, `tenant_id`. No `Authorization`.
3. Metrics: histogram latency + error ratio for `POST /checkout`; payment and DB as separate dependency metrics.
4. SLI: `%` of checkouts completed in 2s without 5xx. SLO: 99.9% over 30 days.
5. Alert: page on 1h burn that would exhaust the budget in 6h, or payment timeout rate > x for 5m. Not: any ERROR log.

## Example 2 — CPU page

**User:** Alert when CPU > 70%.

**Do:** That is noise if p99 is fine. Replace with saturation that predicts user impact (pool > 90%, checkout p99 SLO burn).
