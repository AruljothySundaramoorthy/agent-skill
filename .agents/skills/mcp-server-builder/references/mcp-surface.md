# MCP surface notes

MCP exposes capabilities to a host (e.g. Cursor). The model should never receive a kitchen-sink "doAnything" tool.

## Tools vs resources vs prompts

- **Tool** = an action with side effects or a computed result: `create_ticket`, `run_query` (parameterized), `send_preview`. Name is a verb. Input schema is required. Output is structured and small.
- **Resource** = read-only data the host can fetch: `docs://{id}`, `db://schema/customers`, file-like snapshots. URI + mime type. Not a substitute for a mutation.
- **Prompt** = a reusable, parameterized workflow the user/host picks: "review this diff with our checklist." Not a hidden system prompt dump of secrets.

If the model must *choose* to fetch and then *act*, that is a resource (or a read tool) plus a narrow write tool — not one `handleRequest` blob.

## Schemas, validation, errors

- Every tool argument: type, required, enum when closed, maxLength/maxItems. Validate again in code; do not trust the host.
- Path, SQL, URL, and shell arguments are untrusted. Parameterize DB access. Allow-list tables/operations. Never interpolate the model string into a shell.
- Errors: `invalid_input`, `unauthorized`, `not_found`, `dependency_failed`. Safe message. Log the rest server-side.

## Transports and integration

- **stdio**: local, host spawns the process. Default for desktop hosts.
- **Streamable HTTP / SSE**: remote. Requires auth (token/mTLS), timeouts, and a permission model. Do not expose a bind-all server with tools that can read the home directory.
- DB/API: reuse the project's client and auth. Tools wrap *one* use case (`list_open_invoices`) not `proxy_http(url, method, body)`.
- Permissions: each tool documents what it can touch. Destructive tools need a confirmation argument or a dry-run flag if the host cannot confirm.

## What not to build

- A single `execute` tool that takes a free-form command.
- Duplicating RAG ingest/retrieve — if the job is retrieval quality, that is `rag-llm-architect`; MCP only exposes the retrieve/ask tools.
- Cursor SDK `Agent.create` orchestration — that is the Cursor SDK skill, not this server.

Match the official MCP SDK the repo already uses (TypeScript or Python). Do not invent a custom JSON-RPC dialect.
