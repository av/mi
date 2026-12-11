---
name: floo
description: Deploy a web app to Floo (hosting, Postgres, auth, scheduled jobs, storage). Use when asked to "deploy this", "ship it", "put it online", "host it on Floo", or to add a database, sign-in, cron job, or file storage to an app.
---

Floo builds and runs production web apps for agents: hosting, Postgres, auth, scheduled jobs and storage, managed through its MCP server at `https://api.getfloo.com/mcp` (Streamable HTTP). mi has no MCP client tool, so talk to it over `bash` + `curl`. Docs: https://getfloo.com/docs/guides/mcp: fetch https://getfloo.com/agents.md for the full deploy loop before a first deploy; it is canonical and the tool surface evolves.

## Auth

Needs `FLOO_KEY` in the environment (a Floo API key, created under **API keys** at https://app.getfloo.com/settings). If it is unset, stop and ask the user to set it: never print, commit, or paste the key anywhere else.

```sh
mcp() { curl -sS https://api.getfloo.com/mcp \
  -H "Authorization: Bearer $FLOO_KEY" \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d "$1"; }
# handshake, then list tools: read each tool's input schema before calling it, never guess arguments
mcp '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"mi","version":"1.0"}}}'
mcp '{"jsonrpc":"2.0","method":"notifications/initialized"}'
mcp '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
# call a tool:
mcp '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"list_orgs","arguments":{}}}'
```

Responses may arrive as SSE (`data:` lines): strip the prefix and parse the JSON. If a response carries an `Mcp-Session-Id` header, send it back as a header on later calls.

## Deploy loop

1. **Orient.** `list_orgs`, then `list_apps` for the org: check whether this app already exists before creating anything.
2. **Plan.** Call `plan_deploy` first. It creates nothing; it decides where the code lives (the user's GitHub repo, or hosted by Floo) and names the next tool to call in `next[0].mcp`. Follow that, don't improvise the order.
3. **Create.** `create_app` per the plan. A Floo-hosted app's first deploy starts at once; a GitHub-backed app deploys on push to its branch (`begin_github_setup` / `poll_github_setup` install Floo's GitHub App if needed).
4. **Ship code.** Floo-hosted: `write_files` (each call is one commit that deploys to dev; `list_files` / `read_file` to inspect). GitHub-backed: commit and push normally: the file tools return `409 SOURCE_IS_GITHUB` there, which is expected, not an error to fix.
5. **Configure.** Secrets and config go through `set_env_var`, then `restart_app` to apply: never hardcode a secret into app code or commit one.
6. **Wait and verify.** Poll `get_deploy` with `wait` (up to 25s per call) until the deploy is `live` or `failed`; `get_app_status` says whether a commit is live on dev and what to do next if not. On failure, read `get_logs` (and `list_deploy_steps`) before changing anything. Once live, `curl` the app URL yourself and confirm it serves: a green deploy you never fetched is not verified. Report the live URL and deploy state to the user.

## Guardrails

- `promote_app`, `rollback_deploy`, and `invite_to_app` change what real users see or who can sign in: confirm with the user first, every time.
- For anything the named tools don't cover, `search_api` / `read_api` / `write_api` reach the rest of Floo's `/v1` API: search before assuming an operation doesn't exist.
- Floo offers a 7-day free trial.
