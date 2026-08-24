# Application security review notes

Explain the path: entry point → missing check → impact. No path = no vulnerability claim. Fixes only; no exploit code.

## Authn / authz / tokens

- Authentication answers who. Authorization answers whether this principal may do this to **this resource**. RBAC without an object check (`GET /orders/123` while the order belongs to another tenant) is IDOR — High/Critical.
- JWT: verify signature with the real JWKS/secret, `aud`/`iss`, `exp`. Do not trust payload fields without verify. Store access tokens for minutes, refresh tokens server-side or rotate + reuse detection. Tokens in localStorage + XSS = account takeovers; say so only if XSS is plausible here.
- Session cookies: `Secure`, `HttpOnly`, `SameSite` appropriate to the cross-site model. CSRF matters when cookies are sent cross-site on state-changing requests.

## Input and files

- SQL/NoSQL: any user string concatenated into a query is Critical. Parameterize. Mongo operators in JSON bodies (`$gt`) are injection if passed through.
- XSS: untrusted data into HTML/`innerHTML`/dangerous bindings. Fix by encoding or the framework's safe binding, not a regex.
- SSRF: server fetches a user-supplied URL. Block link-local/metadata ranges and schemes you do not need (`file:`, `gopher:`).
- Path traversal / uploads: resolve and confine to an allow-directory; allow-list extensions and MIME; never serve user files as HTML from the app origin. Cap size.
- Deserialization of untrusted bytes (pickle, Java, YAML) is Critical if reachable.

## Secrets, crypto, deps

- Secrets in source, `.env` committed, tokens in logs or query strings: Critical. Config service + secret manager. Redact auth headers in logs.
- CORS: `Access-Control-Allow-Origin: *` plus `credentials` is a finding. Reflecting arbitrary `Origin` with credentials is High.
- Encryption: TLS in transit; field encryption only with a named key and threat (backups, tenants). Do not invent a crypto scheme.
- Dependencies: flag reachable known-vuln packages the lockfile actually ships. "Run npm audit" is not a finding by itself.

Prefer the project's existing guard/filter/middleware. Do not add a new auth framework to fix one missing check.
