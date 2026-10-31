# API Specification — Accounting MCP

## HTTP

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/health` | Liveness |
| GET | `/register` | Remote gateway install card. No session. Weaver Sync stores the same tools as Setup from `tools/list`. |
| POST | `/mcp` | Streamable HTTP MCP (`initialize`, `tools/list`, `tools/call`) |

## `GET /register`

No session. Response is HTTP 200 JSON with `server_id`, `name`, `version`, and `tools[]` matching `tools/list` (including `x-datumbridge-docs` and `x-datumbridge-capabilities`).
