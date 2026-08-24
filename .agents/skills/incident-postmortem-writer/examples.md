# Incident postmortem writer examples

## Example 1 — blameless, evidenced

**User:** Write a postmortem for the 14:20 checkout outage. Deploy `abc123` added a sync payment call. Traces show 8s spans. Rolled back at 14:41.

**Do:**

- Summary: checkout p99 8s, ~12% timeouts, 21 minutes, restored by rollback of `abc123`.
- Root cause: checkout handler waited on payment with no timeout/idempotency, so a slow payment exhausted the caller budget. Evidence: traces + diff of `abc123`.
- Contributing: no SLO-burn page; customers reported first.
- Not root cause: "the on-call deployed on a Monday."
- Corrective: done when checkout POST has a 2s payment timeout and an idempotency key, covered by an API test.
- Preventive: burn-rate alert on checkout SLI.

## Example 2 — do not fabricate

**User:** Outage last night. I do not have logs. Write a full RCA.

**Do:** Fill Impact/Timeline as `Unknown`. Root cause = `Leading hypothesis` or `Unknown`. Do not state a database deadlock as fact.
