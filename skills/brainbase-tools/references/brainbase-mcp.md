Source: https://docs.brainbaselabs.com/docs/mcp
Source: changelog 2026-07-22 "Brainbase MCP: Manage Your Agents from Claude Code and Codex"
Snapshot: 2026-11-10

# The Brainbase MCP

The Brainbase MCP is a remote Streamable HTTP MCP server at `https://api.brainbaselabs.com/mcp`. It lets an MCP client (Claude Code, Codex, ChatGPT, Claude, Cursor, VS Code) manage the signed-in user's Brainbase agents, evals, orchestrations and tasks. Authorization is Brainbase OAuth with the `mcp:all` scope; no API key goes into client configuration.

It is not one of the tools an agent uses. An MCP server you attach to an agent is covered in `mcp-servers.md`; the servers the platform installs are in `builtin-mcps.md`.

## Connect

| Client | Command |
| --- | --- |
| Claude Code | `claude mcp add --transport http --scope user brainbase https://api.brainbaselabs.com/mcp` |
| Codex | `codex mcp add brainbase --url https://api.brainbaselabs.com/mcp` |
| Others | Add a remote Streamable HTTP server with that URL and let the client start OAuth. No headers or tokens. |

## Everything else

Open the `brainbase-mcp-tools` skill. It holds the per-client steps and troubleshooting, the companion `brainbase-mcp` package, every tool by area, the revision, idempotency and confirmation rules, the calls that spend credits, the CLI-to-MCP command map, and which Brainbase areas the MCP does not reach.

For this skill's own area, the MCP reaches an agent's MCP servers (`mcp_servers_list`, `mcp_servers_upsert`, `mcp_servers_remove`), its apps and their rules (`integrations_*`, `integration_actions_list`, `integration_rules_set`), and its secret names (`secrets_list`, `secrets_remove`). Signing in to a server or an app account is handed to a person with `connect_requests_create`. Functions and browser proxies have no Brainbase MCP tool. Tool names were read from the server's own tool list on 2026-12-01.
