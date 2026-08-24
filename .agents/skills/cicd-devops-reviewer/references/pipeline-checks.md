# Pipeline and deploy notes

## Repeatability and feedback

- Same commit → same artifact. Build once, promote the image/tarball by digest/id. Rebuilding per environment is a drift bug.
- Fast feedback: lint + unit on PR; slower integration/e2e on main or labeled runs. Fail the PR on the cheapest red signal.
- Pin actions/images to SHA or a locked version the team already uses. `latest` is not repeatable.

## Secrets and supply chain

- Secrets from the platform store (Actions secrets/OIDC, Jenkins credentials, CodePipeline + Secrets Manager). Never in YAML, `env:` plaintext, Docker `ARG` that becomes a layer, or PR logs.
- Prefer OIDC to cloud roles over long-lived access keys in CI.
- Scans: dependency and image scan that the repo already has. A new scanner is not a finding. An ignored Critical CVE that is reachable is.

## Images and promote

- Non-root user, minimal base, no secret files, `.dockerignore` so `node_modules`/`.env` do not ship. Multi-stage: build tools stay out of runtime.
- Environments: dev → staging → prod with the same artifact. Prod needs an approval the team already requires, or you recommend adding one — not a new CD product.

## Deploy, migrate, rollback

- Health check after each batch/instance. Rollback = redeploy the previous artifact id, not "rebuild main."
- Rolling: default for stateless. Blue-green: when you need instant revert and can pay double capacity. Canary: when you have a metric that means "bad" and a switch to halt.
- Migrations: expand/contract. Backward-compatible migrate **before** code that depends on it; never drop a column in the same release that still reads it. A migration that cannot run twice (or is not recorded) is Important.
- Pipeline must not apply prod migrate from a laptop-only script if prod deploys from CI.

What to test belongs to `testing-strategist`. This skill only checks that the pipeline *runs* the right suites at the right stage and can revert.
