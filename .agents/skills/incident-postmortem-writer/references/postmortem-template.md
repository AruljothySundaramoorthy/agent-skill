# Postmortem template

Use these headings. If a section is unknown, write `Unknown` and what evidence would fill it. Do not fictionalize a timeline.

```markdown
# Incident: <short name> — <date>

## Summary
2–4 sentences: what failed, user impact, how it ended. No cause debate here.

## Impact
- Who / what (customers, %, region, revenue, SLO burn)
- Start–end (UTC) and duration
- Severity the org actually uses

## Timeline
| Time (UTC) | Event | Source |
| --- | --- | --- |
| | First bad symptom | |
| | Deploy / change if any | |
| | Detected | |
| | Mitigated | |
| | Resolved | |

## Detection
How it was found (alert, customer, dash). If customer-first, that is a preventive gap.

## Symptoms
What users and clients observed (status, latency, errors). Not the diagnosis.

## Evidence
Bullets with links/queries/ids: logs, traces, metrics, deploy SHAs, config diffs. Quote numbers.

## Root Cause
One primary cause, evidence-backed. If unproven, say `Leading hypothesis` and what would confirm it.

## Contributing Factors
Conditions that amplified or hid the failure (missing alert, retry storm, no idempotency, weekend deploy). Not a second "real" root cause unless evidence splits the incident.

## Resolution
What stopped the bleeding (rollback, flag, scale, disable).

## Recovery
When user impact returned to baseline; leftover backlog/DLQ/rebuild.

## Corrective Actions
- [ ] <change> — done when <testable outcome> — owner if known

## Preventive Actions
- [ ] <detection or guardrail> — done when <alert/test/constraint exists>

## Lessons Learned
What the system taught us. No individual blame. Optional: what went well (detection speed, rollback).
```

Corrective vs preventive: corrective removes the cause (fix the unique constraint, the bad migrate). Preventive shortens the next one (alert, rehearsal, game-day). Both must be technical and verifiable.

Do not include names as the cause. Do not copy guesses from chat into Root Cause.
