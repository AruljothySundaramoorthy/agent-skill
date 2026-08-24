# Test level notes

Pick the cheapest test that would have caught the bug. Duplicate coverage of the same behavior at three levels is drag.

| Level | Best for | Not for |
| --- | --- | --- |
| Unit | Pure rules, mappers, validators, pricing, policy | Wiring HTTP, real DB, "service called X" |
| Integration / API | One process + real adapter (DB, queue) or HTTP contract | Full browser journeys |
| Component | UI state and rendering with stubbed I/O | Deployed-env smoke |
| E2E (Playwright/Cypress) | One or two critical user paths | Every validation message |

## Mocks and fixtures

- Mock I/O you do not own (payment network, third-party HTTP). Do not mock the class under test's private collaborators just to assert call order.
- Prefer the project's test DB / testcontainers / in-memory substitute when the risk is SQL or persistence.
- Fixtures are valid domain examples, not 200-line dumps. Shared mutable fixtures that leak across tests are flake.

## Flake and scenarios

- Flake sources: time, randomness, shared state, real network, animation, `waitForTimeout`, unordered lists, parallel tests on one row. Fix the cause; do not raise a retry count and call it stable.
- Always consider: empty, invalid input, unauthorized, conflict/duplicate, timeout from a dependency, concurrent double-submit if the domain can race.
- Concurrency tests belong where the race lives (unique constraint, idempotency key), not in a random sleep E2E.

## Coverage

Coverage is a flashlight: uncovered *important* branches are useful; 95% on getters is not. Do not add tests solely to move a badge. Do not fail a PR on a global percentage if the repo does not already enforce it.

CI only runs tests; *what* to test is this skill. Pipeline wiring is `cicd-devops-reviewer`.
