# Agent Skills

Project-level [Cursor Agent Skills](https://cursor.com/docs/skills) for production engineering: reviews, architecture, debugging, and delivery.

Each skill teaches the agent to act like a senior specialist. Skills auto-apply from the prompt (and, where set, from matching files). You can also invoke one with `/skill-name`.

## How to use

1. Open this repo (or copy `.agents/skills/` into another project).
2. Cursor loads skills from `.agents/skills/` automatically.
3. Ask in Agent chat. Example: *Review this NestJS controller for DTO validation and transactions.*
4. To force a skill, type `/` and pick the name (for example `/production-debugger`).
5. Confirm loaded skills under **Customize → Skills**.

Skills are not always-on rules. The agent chooses them from the `description` in each `SKILL.md`.

## Skills

### Application code

| Skill | Use when |
| --- | --- |
| [angular-enterprise-reviewer](.agents/skills/angular-enterprise-reviewer/SKILL.md) | Review, refactor, or implement Angular (standalone, signals, RxJS, CD, a11y) |
| [nestjs-production-reviewer](.agents/skills/nestjs-production-reviewer/SKILL.md) | NestJS / Node backends: modules, DI, DTOs, workers, shutdown |

### Architecture

| Skill | Use when |
| --- | --- |
| [system-design-architect](.agents/skills/system-design-architect/SKILL.md) | System design, scale, distributed systems — start simple, bottleneck-driven |
| [aws-serverless-architect](.agents/skills/aws-serverless-architect/SKILL.md) | Lambda, API Gateway, DynamoDB, S3, SQS/SNS/EventBridge, IAM |
| [kafka-event-driven-architect](.agents/skills/kafka-event-driven-architect/SKILL.md) | Kafka / brokers: topics, delivery semantics, DLQ, idempotency |
| [rag-llm-architect](.agents/skills/rag-llm-architect/SKILL.md) | RAG / embeddings / vector search — retrieval quality vs generation quality |
| [mcp-server-builder](.agents/skills/mcp-server-builder/SKILL.md) | Model Context Protocol servers: tools, resources, prompts |

### Reliability and data

| Skill | Use when |
| --- | --- |
| [api-reliability-reviewer](.agents/skills/api-reliability-reviewer/SKILL.md) | REST/HTTP contracts, retries, timeouts, idempotency |
| [database-performance-reviewer](.agents/skills/database-performance-reviewer/SKILL.md) | SQL/NoSQL schema, indexes, plans, N+1, pooling, locks |
| [application-security-reviewer](.agents/skills/application-security-reviewer/SKILL.md) | Security review with an attack path (Critical / High / Medium / Low) |

### Operate and ship

| Skill | Use when |
| --- | --- |
| [production-debugger](.agents/skills/production-debugger/SKILL.md) | Live incident: symptoms → evidence → hypothesis → cause |
| [observability-engineer](.agents/skills/observability-engineer/SKILL.md) | Logs, metrics, traces, SLI/SLO, actionable alerts |
| [incident-postmortem-writer](.agents/skills/incident-postmortem-writer/SKILL.md) | Blameless RCA after the incident |
| [testing-strategist](.agents/skills/testing-strategist/SKILL.md) | Which test level to write; flake, mocks, coverage |
| [cicd-devops-reviewer](.agents/skills/cicd-devops-reviewer/SKILL.md) | Pipelines, Docker, secrets, promote, migrate, rollback |

## Which skill to pick

| Situation | Skill |
| --- | --- |
| Outage happening now | `production-debugger` |
| Design dashboards / alerts | `observability-engineer` |
| Write-up after an outage | `incident-postmortem-writer` |
| Kafka topics and consumers | `kafka-event-driven-architect` |
| AWS SQS / SNS / EventBridge | `aws-serverless-architect` |
| End-to-end system sketch | `system-design-architect` |
| Slow query / missing index | `database-performance-reviewer` |
| Retry / timeout / HTTP contract | `api-reliability-reviewer` |
| Authz, injection, JWT, secrets | `application-security-reviewer` |
| What to test | `testing-strategist` |
| How CI runs and deploys tests | `cicd-devops-reviewer` |
| RAG quality | `rag-llm-architect` |
| MCP tools vs resources | `mcp-server-builder` |

## Skill layout

```text
.agents/skills/<skill-name>/
├── SKILL.md          # Frontmatter + instructions (required)
├── examples.md       # Prompt → expected response
└── references/       # Detail loaded on demand
```

`SKILL.md` frontmatter:

- `name` — matches the folder name
- `description` — what the skill does and when the agent should use it
- `paths` — optional globs; used when the agent is on matching files

Shared rules across skills: inspect existing code first, keep project conventions, avoid extra abstractions, prefer incremental production-ready changes, and separate assumptions from evidence.

## Adding a skill

1. Create `.agents/skills/<name>/SKILL.md` with YAML `name` and `description`.
2. Write the description in third person with **what** and **when** (trigger words). Omit `disable-model-invocation` so the agent can auto-select it.
3. Keep `SKILL.md` short. Put checklists in `references/` and sample outputs in `examples.md`.
4. Give the skill one job. Add a `Do not use for…` line if it would collide with an existing skill.

See the [Cursor skills docs](https://cursor.com/docs/skills).
