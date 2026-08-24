# CI/CD DevOps reviewer examples

## Example 1 — secret and artifact

**User:** Review `.github/workflows/deploy.yml`.

**Do:**

```markdown
### Critical
- **[deploy.yml:18]** `AWS_SECRET_ACCESS_KEY` hardcoded
  What is wrong: secret in pipeline config (and git history).
  Why it matters: anyone with repo read can use the account.
  How to fix it: delete it, rotate the key, use OIDC `role-to-assume`.

### Important
- **[deploy.yml:40]** `docker build` again in prod
  What is wrong: prod is not the staging image.
  Why it matters: you cannot roll back to the artifact you tested.
  How to fix it: build once, push digest, deploy that digest in every env.
```

## Example 2 — skip a canary fashion change

**User:** We roll with a health check. Add canary.

**Do:** Rolling + previous digest is enough unless they have a user metric to halt a 5% bake. Do not add a canary product for style.
