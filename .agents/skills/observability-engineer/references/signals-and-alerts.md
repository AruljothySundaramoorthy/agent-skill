# Signals and alerts

Three pillars, one request: the same correlation/request id in the log line, the metric dimension if you must, and the trace.

## Logs

- Structured JSON. One event per request at info (method, route, status, duration_ms, request_id, user/tenant id if safe). Errors get exception type + message, not a stack in the client.
- Never log passwords, tokens, cookies, `Authorization`, full PANs, session ids, or raw PII payloads. Redact query strings that carry tokens.
- Debug logs are not a production strategy. Sample or gate them.

## Metrics and traces

- Latency: histogram (p50/p95/p99), not a single average. Error rate and throughput on the same slice (route, caller, dependency).
- Saturation: pool usage, queue depth, iterator age, heap, CPU, disk. These predict the outage the error rate will confirm.
- Dependencies: separate calls (DB, HTTP, broker). A 5xx that is "our handler" vs "payment-gateway timeout" must be distinguishable.
- Traces: create a span at the edge, propagate W3C/`traceparent` or the project's propagator. Child spans on outbound I/O. Tail-sample errors and slow traces if volume is high.
- OpenTelemetry or CloudWatch: match what the repo already emits. Do not add a second agent "for completeness."

## SLI, SLO, alerts

- SLI = a number a user would recognize (availability of checkout POST, p99 of search). SLO = target + window. Error budget is what allows deploys.
- Page a human when: SLO burn is fast, a dependency is down and users fail, lag/DLQ grows past a bound, saturation will exhaust in minutes.
- Do not page on: single errors, CPU > 70% with spare latency, deploy-time blips without a burn-rate check, "log contains ERROR."
- Every alert: threshold, window, why it matters, who owns it, first query/dashboard. If you cannot write those, do not create the alert.

## Health checks

- Liveness: process stuck? cheap, no dependency fan-out (avoid self-DoS).
- Readiness: fail when this instance should not receive traffic (unrun migration, cache required-and-down).
- Do not make `/health` query every database on every probe without a cache/timeout.

Live outages: gather evidence here, then hand investigation to `production-debugger`. Afterward, `incident-postmortem-writer` records the gap this telemetry missed.
