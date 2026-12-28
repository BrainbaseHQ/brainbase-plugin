Source: the Brainbase MCP's own tool list (`tools/list` at https://api.brainbaselabs.com/mcp), read 2026-12-01
Source: https://docs.brainbaselabs.com/docs/mcp
Source: BrainbaseHQ/brainbase-mcp 0.1.2, skills/brainbase-mcp/reference.md and skills/brainbase-mcp/SKILL.md
Snapshot: 2026-12-01

# What the Brainbase MCP reaches, skill by skill

Each `brainbase-*` skill states its own coverage in one line. This file is the full matrix behind those lines. Tool names are defined in `tool-inventory.md`; the connected tool list wins over both files.

## The states

| State | Meaning | What the agent does |
| --- | --- | --- |
| Tools | The MCP has tools for the skill's main operations. | Use them, following `safety-contract.md`. Named gaps fall back as below. |
| Fields only | The MCP has no tool for the area's data, but a field or switch on another tool touches it. | Set the field; everything else falls back. |
| Mapping | Used for `brainbase-cli` only. The CLI is the other way to operate Brainbase, not an area of it, so its commands are mapped to tools instead of given a state. | Read `cli-to-mcp-map.md`. |

No skill is in a "none" state any more: every area has at least a field or a read.

## The fallback

Work through these in order:

1. A hand-off tool. When the missing step is a sign-in, a consent screen, or a secret value, `connect_requests_create` or `console_links_get` gives the person a link, and a read confirms the result. This works from any client, with or without a shell.
2. A shell with the `brainbase` CLI signed in, or an API key already in the environment: use the CLI or API path the skill gives.
3. A shell without credentials: the CLI needs `brainbase login` or a PAT, which only the human can supply. Ask them to sign in; never ask for the token value.
4. No shell (ChatGPT, Claude chat, a locked-down client): give the human the console steps from the skill, with the docs link. Do the part the MCP can do first.

When the user asks for something no tool does, offer to send it to the Brainbase team with `feedback_submit`.

## Matrix

| Skill | State | MCP tools | Not reachable through the MCP |
| --- | --- | --- | --- |
| `brainbase-platform` | Tools | `agents_*`, `instructions_update`, `agent_versions_*`, `tasks_*`, `orgs_list`, `teams_*`, `templates_search`, `templates_get`, `playbooks_*`, `feedback_submit` | Threads and inline agent specs (`POST /v2/threads`), modes |
| `brainbase-orchestration` | Tools | `orchestrations_*`, `orchestration_members_*`, `orchestration_edges_*`, `schedules_*`, `webhooks_*`, `app_trigger_catalog_search`, `app_triggers_*`, `decisions_*`, `orchestration_shared_get`, `orchestration_mcp_servers_*`, `orchestration_secrets_remove`, `tasks_tree`, `tasks_stop_tree`, `board_get`, `board_posts_create` | A webhook trigger's URL, a shared secret's value (console page from `orchestration_shared_get`), manifests, workflows |
| `brainbase-evals` | Tools | `evals_list`, `evals_get`, `evals_create`, `evals_update`, `evals_delete`, `evals_run`, `evals_results` | Nothing named in the sources |
| `brainbase-benchmarks` | Tools | `benchmarks_*`, `benchmark_revisions_list`, `benchmark_runs_*`, `benchmark_results`, `benchmark_attempts_get`, `benchmark_baselines_set` | Importing from a local file or a manifest with bundled files (console, `console_links_get` job `benchmark_import`), exporting results as a zip, transcripts and file contents of an attempt |
| `brainbase-skills` | Tools | `skills_search`, `skills_get`, `skills_attach`, `skills_detach` | Publishing, local skill upload, installing into a local harness |
| `brainbase-tools` | Tools | `mcp_servers_*`, `integrations_*`, `integration_actions_list`, `integration_rules_set`, `integration_contexts_end`, `secrets_list`, `secrets_remove`, `connect_requests_*`, `console_links_get`; `browser_enabled` on `agents_update`; `designs_*` | Credential values, signing in to a server or app (hand-off), creating an integration context, functions, browser proxies |
| `brainbase-surfaces` | Tools | `surfaces_list`, `surfaces_get`, `surfaces_configure`, `surfaces_disconnect`, `meeting_calendar_set`, `phone_whitelist_update`, `connect_requests_*` | The sign-in itself (hand-off), phone number search, purchase, and release, Linear app setup and disconnect (console pages from `console_links_get`) |
| `brainbase-interfaces` | Tools | `interfaces_*`, `interface_history_list`, `interface_source_get`, `operations_get`, `tasks_create` with `interface_id`, `members_list` | Source files that are not text or exceed 256 KB to read |
| `brainbase-sandboxes` | Tools | `machines_list`, `machines_remove`, `task_files_*`, `shared_files_*`, `agent_warm_sandboxes_*`, `interfaces_preview`; `machine_kind` on `agents_create`; `entrypoint` and `shared_folder_enabled` on `agents_update` | Machine size, large or non-text file transfer, preview URLs outside interfaces |
| `brainbase-permissions` | Tools | `orgs_list`, `teams_list`, `teams_create`, `teams_update`, `teams_delete`, `members_list`, `secrets_list`, `secrets_remove`, `integration_rules_set` | Roles, invitations, tokens (console page from `console_links_get` job `tokens`), secret values, spend limits |
| `brainbase-llm-gateway` | Tools | `models_list`; `default_model` on `agents_create` and `agents_update`; `model` and `clear_model` on `tasks_update`; `default_model` on `tasks_create` and `evals_run` | Bring Your Own Bedrock, vendor keys (a secret value, so a console hand-off) |
| `brainbase-payments` | Tools | `billing_get`; `credit_limit` on `orchestrations_create` and `orchestrations_update` | Buying credits, auto top-up, project spend limits, invoices, purchase requests. Payment happens on the Billing page. |
| `brainbase-memory` | Fields only | `memory_enabled` on `agents_update` and `orchestrations_update`; `orchestration_shared_get` says whether members share one memory | Memory tables and rows; `playbooks_*` covers the neighbouring playbook layer only |
| `brainbase-cli` | Mapping | See `cli-to-mcp-map.md` | Login, tokens, manifests, link and sync, registry publishing, local harness installs, the full-screen app |

## Credits

MCP calls that start work spend credits the same way the CLI and API do. The list is in `safety-contract.md` under "Billable calls". Say so and get the user's go-ahead first; `billing_get` reads what is left. Credit mechanics are in `brainbase-payments`.
