# NestJS production review notes

Cite real files. Skip items that do not apply.

## Module boundaries and DI

- A module owns its controllers, providers, and exported public surface. Do not import a feature module only to reach a private provider.
- `forwardRef` is a smell: split the shared contract or invert the dependency.
- Controllers: HTTP mapping, auth entry, DTO in/out. Services: business rules and persistence orchestration. No TypeORM/Prisma calls in controllers. No `req`/`res` in services.
- Inject contracts (`@Inject(TOKEN)` + interface) only when there are multiple implementations or a test seam already used in the repo. Do not add tokens for a single class.

## Validation and errors

- Every inbound body/query/param that can be malformed needs a DTO with `class-validator` (or the project's equivalent) and a global `ValidationPipe` (`whitelist`, `forbidNonWhitelisted`, `transform`).
- Throw domain/HTTP exceptions the app already uses. Do not `throw new Error('...')` across a request boundary.
- A global filter should map unknown errors to a safe 500 without leaking SQL or stack traces to clients. Log the original error with the request id.
- Custom exceptions carry a stable `code` and HTTP status. Do not invent a parallel error hierarchy if `HttpException` + one filter already exists.

## Auth, guards, interceptors, middleware

- Authentication: prove identity. Authorization: check role/permission/resource. Do not put both as ad-hoc `if` in every handler if a guard already exists.
- Guards for route access. Interceptors for cross-cutting response/transform/timeout. Middleware for raw request concerns (body, CORS, request-id assignment) that must run before guards.
- Public routes must be explicit (`@Public()` or equivalent). Missing auth on a mutating endpoint is Critical.

## Logging and correlation IDs

- Assign or propagate a correlation/request ID at the edge (middleware or interceptor) and put it on every log line and outbound call.
- Log: method, path, status, duration, user id if present, exception name. Do not log secrets, tokens, passwords, or full PII payloads.
- Prefer the project's logger (`Logger` / Pino / Winston). Do not add `console.log`.

## Data and transactions

- Queries that change multiple rows/tables and must succeed together need an explicit transaction (`QueryRunner`, Prisma `$transaction`, or the repo's decorator). Flag "check then write" without a transaction or unique constraint.
- Bound list queries. No unbounded `find()` in request paths.
- Do not pass client-controlled raw SQL fragments.

## Async, leaks, shutdown

- Every promise in a request path is `await`ed or explicitly backgrounded with error handling. No floating promises in interceptors, lifecycle hooks, or workers.
- `async` without `await` is a finding. `forEach(async ...)` is a finding.
- Event listeners, intervals, queue consumers, and DB pools must be stopped in `onModuleDestroy`. `enableShutdownHooks()` (or the platform equivalent) must be on in production bootstrap.
- Workers must not share request-scoped providers they cannot resolve.

## Config, security, tests, performance

- Read config through `ConfigModule` / the project's config service. `process.env.X` sprinkled in services is a finding unless that is the established pattern.
- Fail fast on missing required env at bootstrap. Do not default secrets.
- Security: parameterized queries, guarded routes, no stack traces to clients, tight CORS, rate limit on auth endpoints if the app is public.
- Unit-test services with the Nest testing module or the repo's equivalent. Controllers get thin e2e/supertest coverage for auth and validation, not business-rule dumps.
- N+1 queries, unbounded payloads, and missing timeouts on outbound HTTP are production issues, not style nits.
