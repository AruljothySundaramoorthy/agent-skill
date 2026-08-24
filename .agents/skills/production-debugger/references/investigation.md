# Production investigation notes

Stabilize users first if they are down (rollback, disable flag, shed load). Then find the cause. A restart that clears a symptom is not a root cause.

## Symptoms and impact

- What the user or client sees (status, timeout, wrong data), not the first log line you like.
- Blast radius: one tenant, one endpoint, one region, one deploy artifact, all traffic.
- Rate: errors/min, p99 vs baseline, % of requests. Intermittent + low rate still needs a clock and a correlation id.

## Timeline and recent changes

- First occurrence, last good, whether it tracks deploy, config, traffic, or a dependency incident.
- Check: deploys, feature flags, IAM/policy, env vars, migrations, infra, cron, certificate expiry, dependency status.
- If the clock is unknown, get it before rewriting code.

## Logs, metrics, traces

- Follow one correlation/request ID across the edge, app, DB, queue, and third party. Do not bounce between unrelated error strings.
- Logs: the first error in the chain, not the last retry. Watch for timeouts, pool exhaustion, 429s, OOM, and "started but no finished."
- Metrics before intuition: error ratio, latency histogram, saturation (CPU, memory, threads, DB connections, queue depth, iterator age), dependency latency.
- Traces: where time went (app vs DB vs HTTP). A 30s handler with 29s in a dependency is not an app-logic bug until that call is explained.

## Hypotheses

Each hypothesis must be falsifiable:

- Statement
- Evidence already consistent with it
- Evidence that would kill it
- Next check (query, dashboard, code path, reproduce)

Work the cheapest discriminating test first. Do not "try a fix" to test a hypothesis in production if a metric or log can disprove it.

Common production shapes (use only if evidence matches):

- Deploy/config mismatch (wrong env, bad secret, migrated code vs unmigrated schema)
- Downstream timeout + retry amplification
- Connection/pool exhaustion or lock waits
- Cache stampede or stale-cache correctness bug
- Poison message / hot shard / partition imbalance
- Race or lost update under concurrency
- Leak: heap, event listeners, unclosed clients (growth over time, not a one-shot 500)
- Resource limits: memory, CPU throttle, disk, fd count
- Network: DNS, TLS, idle timeouts, MTU, security group / NACLs

## Cause, fix, prevention

- Root cause is the change or invariant that, if reversed, stops the class of failure — not the first process you restarted.
- Fix: smallest safe change. Rollback beats a speculative refactor during an incident.
- Prevention: the assertion, test, alarm, or migration check that would have caught this before users did. One or two, not a program.

If data is missing, ask for the exact field (deploy id, request id, dashboard, stack trace). Do not invent a narrative to look complete.
