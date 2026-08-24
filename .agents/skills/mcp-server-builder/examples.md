# MCP server builder examples

## Example 1 — invoices

**User:** MCP server: list invoices and void one.

**Do:**

- Resource: `invoice://{id}` and `invoice://list?status=open` — retrievable context.
- Tool: `void_invoice` — action. Input: `{ "type":"object", "required":["invoiceId","confirm"], "additionalProperties": false, "properties": { "invoiceId": { "type":"string", "maxLength": 64 }, "confirm": { "const": true } } }`.
- Prompt (optional): "void-invoice-check" workflow that asks for confirm.
- Transport: stdio if Cursor local. Parameterized SQL only; allow-listed status values.

## Example 2 — generic proxy

**User:** Tool `http_request({ url, method, body })`.

**Do:** Critical. That is arbitrary SSRF and credential abuse. Replace with one tool per allowed action against a fixed base URL.
