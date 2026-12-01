Source: the Brainbase MCP's own tool list (`tools/list` at https://api.brainbaselabs.com/mcp), read 2026-12-01
Source: https://docs.brainbaselabs.com/cli/commands (generated from `brainbase --help --json`, @brainbase-labs/cli 0.70.5); https://docs.brainbaselabs.com/docs/mcp
Source: BrainbaseHQ/brainbase-mcp 0.1.2, skills/brainbase-mcp/reference.md and skills/brainbase-mcp/SKILL.md
Snapshot: 2026-12-01

# CLI commands and their Brainbase MCP tools

## Contents

- Choosing between the CLI and the MCP
- Command map
- Commands a person finishes
- Commands with no MCP tool

## Choosing between the CLI and the MCP

The two write differently. The CLI can work from a folder: `brainbase agent push` uploads what changed in the folder since the last pull and stops when the cloud changed the same thing. The MCP makes one targeted change at a time, guarded by a revision, and never works from a manifest. The CLI's per-item commands (`brainbase agent playbook update`, `brainbase agent secret unset`, and the like) are the closest match to MCP tools.

When a session has both:

- Use the path that is already authenticated and that the user is working in. A linked folder with a manifest means the CLI; a chat with no checkout means the MCP.
- Do not mix paths on one resource in one piece of work.
- CI and other unattended runs use the CLI with a PAT. The MCP's OAuth needs a person.
- After MCP writes to an agent that also has a linked folder, run `brainbase agent pull` in that folder before the next push, so the push does not stop on a conflict with the MCP's change. Do not use `--force` to get past one: it overwrites the cloud with the local copy.
- Large or non-text files go through the CLI; the file tools carry text only.

## Command map

Commands are written without the leading `brainbase` (or `bb`). Rows that share the same tools are merged. An MCP call never writes local files, never waits (poll instead), and takes ids rather than names.

### agent

| CLI | MCP tools |
| --- | --- |
| `agent app action list` | `integration_actions_list` |
| `agent app allow`, `agent app ask`, `agent app deny` | `integration_rules_set` |
| `agent app context end` | `integration_contexts_end` |
| `agent app list` | `integrations_list` |
| `agent app remove` | `integrations_remove` |
| `agent app rule list` | `integrations_list`, `integration_actions_list` |
| `agent app search` | `integrations_search` |
| `agent browser disable`, `agent browser enable` | `agents_update` |
| `agent browser status` | `agents_get` |
| `agent connection list` | `surfaces_list` |
| `agent create` | `agents_create` |
| `agent delete` | `agents_delete` |
| `agent disconnect` | `surfaces_disconnect`, `integrations_remove` |
| `agent entrypoint clear`, `agent entrypoint set` | `agents_update` |
| `agent entrypoint edit` | `agents_get`, `agents_update` |
| `agent entrypoint get` | `agents_get` |
| `agent evaluation create` | `evals_create` |
| `agent evaluation delete` | `evals_delete` |
| `agent evaluation get` | `evals_get` |
| `agent evaluation list` | `evals_list` |
| `agent evaluation run` | `evals_run` |
| `agent evaluation run list` | `evals_results` |
| `agent evaluation update` | `evals_update` |
| `agent filesystem delete` | `shared_files_delete` |
| `agent filesystem disable`, `agent filesystem enable` | `agents_update` |
| `agent filesystem get` | `shared_files_read` |
| `agent filesystem list` | `shared_files_list` |
| `agent filesystem status` | `agents_get` |
| `agent filesystem upload` | `shared_files_write` |
| `agent get` | `agents_get` |
| `agent instructions edit` | `agents_get`, `instructions_update` |
| `agent instructions get` | `agents_get` |
| `agent instructions set` | `instructions_update` |
| `agent list` | `agents_list` |
| `agent mcp add`, `agent mcp disable`, `agent mcp enable` | `mcp_servers_upsert` |
| `agent mcp list` | `mcp_servers_list` |
| `agent mcp remove` | `mcp_servers_remove` |
| `agent memory disable`, `agent memory enable` | `agents_update` |
| `agent memory status` | `agents_get` |
| `agent playbook create`, `agent playbook update` | `playbooks_upsert` |
| `agent playbook delete` | `playbooks_archive` |
| `agent playbook get`, `agent playbook list` | `playbooks_list` |
| `agent pull` | `agents_get`, `playbooks_list`, `mcp_servers_list`, `evals_list`, `secrets_list` |
| `agent push` | `agents_update`, `instructions_update`, `skills_attach`, `skills_detach`, `mcp_servers_upsert`, `mcp_servers_remove`, `playbooks_upsert`, `playbooks_archive`, `evals_create`, `evals_update`, `evals_delete`, `secrets_remove`, `console_links_get` |
| `agent runtime get` | `agents_get` |
| `agent runtime set` | `agents_update` |
| `agent secret list` | `secrets_list` |
| `agent secret unset` | `secrets_remove` |
| `agent skill install` | `skills_attach` |
| `agent skill list` | `agents_get` |
| `agent skill uninstall` | `skills_detach` |
| `agent status` | `agents_get_revision`, `agents_get`, `secrets_list` |
| `agent surface chat configure`, `agent surface github configure`, `agent surface linear configure`, `agent surface meeting configure`, `agent surface meeting image clear`, `agent surface meeting image upload`, `agent surface phone configure`, `agent surface slack configure` | `surfaces_configure` |
| `agent surface chat status`, `agent surface github status`, `agent surface linear status`, `agent surface meeting calendar status`, `agent surface meeting status`, `agent surface phone status`, `agent surface phone whitelist list`, `agent surface slack status` | `surfaces_get` |
| `agent surface github wait`, `agent surface linear wait`, `agent surface slack wait` | `connect_requests_get`, `surfaces_get` |
| `agent surface list` | `surfaces_list` |
| `agent surface meeting calendar configure`, `agent surface meeting calendar create` | `meeting_calendar_set` |
| `agent surface phone whitelist add`, `agent surface phone whitelist remove` | `phone_whitelist_update` |
| `agent update` | `agents_update` |
| `agent version diff` | `agent_versions_diff` |
| `agent version get` | `agent_versions_get` |
| `agent version label` | `agent_versions_label` |
| `agent version list` | `agent_versions_list` |
| `agent version pin` | `agent_versions_pin` |
| `agent version restore` | `agent_versions_restore` |
| `agent version unpin` | `agent_versions_unpin` |
| `agent warm-sandboxes get` | `agent_warm_sandboxes_get` |
| `agent warm-sandboxes set` | `agent_warm_sandboxes_set` |

### benchmark (beta)

| CLI | MCP tools |
| --- | --- |
| `benchmark archive`, `benchmark restore` | `benchmarks_archive` |
| `benchmark artifact list`, `benchmark attempt get` | `benchmark_attempts_get` |
| `benchmark baseline clear`, `benchmark baseline set` | `benchmark_baselines_set` |
| `benchmark baseline get`, `benchmark diagnosis list`, `benchmark history get`, `benchmark result get` | `benchmark_results` |
| `benchmark create` | `benchmarks_create` |
| `benchmark export`, `benchmark get`, `benchmark pull` | `benchmarks_get` |
| `benchmark import` | `benchmarks_create`, `benchmarks_publish`, `benchmarks_import_hf`, `console_links_get` |
| `benchmark list` | `benchmarks_list` |
| `benchmark publish` | `benchmarks_publish` |
| `benchmark push` | `benchmarks_update` |
| `benchmark revision list` | `benchmark_revisions_list` |
| `benchmark run` | `benchmark_revisions_list`, `benchmark_runs_plan`, `benchmark_runs_start`, `benchmark_runs_get` |
| `benchmark run cancel` | `benchmark_runs_cancel` |
| `benchmark run get`, `benchmark run list`, `benchmark run watch` | `benchmark_runs_get` |
| `benchmark run plan` | `benchmark_runs_plan` |
| `benchmark run resume` | `benchmark_runs_resume` |
| `benchmark run start` | `benchmark_runs_start` |

### board

| CLI | MCP tools |
| --- | --- |
| `board member list`, `board post get`, `board post list` | `board_get` |
| `board post create` | `board_posts_create` |

### interface

| CLI | MCP tools |
| --- | --- |
| `interface access` | `interfaces_set_access`, `interfaces_get` |
| `interface address set` | `interfaces_set_address` |
| `interface archive`, `interface unarchive` | `interfaces_archive` |
| `interface build` | `tasks_create`, `tasks_get`, `interfaces_get` |
| `interface build list`, `interface release list`, `interface version list` | `interface_history_list` |
| `interface create` | `interfaces_create`, `interfaces_set_access` |
| `interface get`, `interface open` | `interfaces_get` |
| `interface list` | `interfaces_list` |
| `interface preview` | `interfaces_preview` |
| `interface publish` | `interfaces_publish`, `operations_get` |
| `interface rebuild` | `interfaces_rebuild`, `operations_get` |
| `interface rename`, `interface threads` | `interfaces_update` |
| `interface rollback` | `interfaces_rollback` |
| `interface upload` | `interface_source_get`, `interfaces_upload_source`, `interfaces_rebuild`, `interfaces_publish` |

### machine, member, model, status, team

| CLI | MCP tools |
| --- | --- |
| `machine delete` | `machines_remove` |
| `machine list` | `machines_list` |
| `member list` | `members_list` |
| `model list` | `models_list` |
| `status` | `agents_get_revision` |
| `team create` | `teams_create` |
| `team delete` | `teams_delete` |
| `team list` | `orgs_list`, `teams_list` |
| `team update` | `teams_update` |

### orchestration

| CLI | MCP tools |
| --- | --- |
| `orchestration agent add` | `orchestration_members_add` |
| `orchestration agent create` | `agents_create`, `orchestration_members_add`, `orchestration_edges_upsert` |
| `orchestration agent list` | `orchestrations_get` |
| `orchestration agent remove` | `orchestration_members_remove` |
| `orchestration create` | `orchestrations_create`, `orchestration_edges_upsert`, `schedules_upsert`, `webhooks_upsert` |
| `orchestration decision get` | `orchestrations_get` |
| `orchestration decision set` | `decisions_upsert`, `decisions_remove` |
| `orchestration delete` | `orchestrations_delete` |
| `orchestration edge list` | `orchestrations_get` |
| `orchestration edge remove` | `orchestration_edges_remove` |
| `orchestration edge set` | `orchestration_edges_upsert` |
| `orchestration get` | `orchestrations_get`, `orchestration_shared_get` |
| `orchestration list` | `orchestrations_list` |
| `orchestration mcp add` | `orchestration_mcp_servers_upsert` |
| `orchestration mcp list` | `orchestration_shared_get` |
| `orchestration mcp remove` | `orchestration_mcp_servers_remove` |
| `orchestration memory disable`, `orchestration memory enable` | `orchestrations_update` |
| `orchestration memory status` | `orchestration_shared_get` |
| `orchestration pull` | `orchestrations_get`, `agents_get` |
| `orchestration push` | `orchestrations_update`, `orchestration_members_add`, `orchestration_members_remove`, `orchestration_edges_upsert`, `orchestration_edges_remove`, `schedules_upsert`, `schedules_remove`, `webhooks_upsert`, `webhooks_remove`, `decisions_upsert`, `decisions_remove` |
| `orchestration schedule list` | `orchestrations_get` |
| `orchestration schedule remove` | `schedules_remove` |
| `orchestration schedule set` | `schedules_upsert` |
| `orchestration schedule test` | `schedules_test` |
| `orchestration secret list` | `orchestration_shared_get` |
| `orchestration secret unset` | `orchestration_secrets_remove` |
| `orchestration self-loop remove` | `orchestration_edges_remove` |
| `orchestration self-loop set` | `orchestration_edges_upsert` |
| `orchestration status` | `orchestrations_get` |
| `orchestration trigger add` | `app_trigger_catalog_search`, `app_triggers_upsert`, `connect_requests_get` |
| `orchestration trigger catalog get`, `orchestration trigger catalog list` | `app_trigger_catalog_search` |
| `orchestration trigger fire` | `webhooks_fire` |
| `orchestration trigger list` | `app_triggers_list`, `orchestrations_get` |
| `orchestration trigger remove` | `app_triggers_remove` |
| `orchestration trigger run list` | `app_triggers_list` |
| `orchestration trigger set` | `app_triggers_upsert` |
| `orchestration trigger test` | `app_triggers_test` |
| `orchestration update` | `orchestrations_update` |

### skill and template

| CLI | MCP tools |
| --- | --- |
| `skill info` | `skills_get` |
| `skill search` | `skills_search` |
| `template info` | `templates_get` |
| `template search` | `templates_search` |

### task

| CLI | MCP tools |
| --- | --- |
| `task create` | `tasks_create` |
| `task delete` | `tasks_delete` |
| `task files cat`, `task files download` | `task_files_read` |
| `task files delete` | `task_files_delete` |
| `task files list` | `task_files_list` |
| `task files upload` | `task_files_write` |
| `task get` | `tasks_get`, `evals_results` |
| `task list` | `tasks_list` |
| `task logs` | `tasks_events` |
| `task send` | `tasks_followup` |
| `task stop` | `tasks_interrupt`, `tasks_stop_tree` |
| `task tree` | `tasks_tree` |
| `task update` | `tasks_update` |

Notes on the map:

- `agent pull` and `orchestration pull` map to reads; `agent push` and `orchestration push` map to one targeted call per change.
- `agent create` through the MCP needs `group_id` and an idempotency key, takes instructions inline, and writes no manifest.
- `task create --wait` has no equivalent; poll `tasks_get`. `task logs --follow` becomes repeated `tasks_events` reads.
- `interface build` is `tasks_create` with `interface_id`; `interface upload` is `interfaces_upload_source`, then `interfaces_rebuild` and `interfaces_publish`.
- `benchmark run` is `benchmark_runs_plan`, then `benchmark_runs_start`, then polling `benchmark_runs_get`.
- `benchmark attempt stop` and `benchmark run retry` have no tool named in the sources; check the connected tool list.

## Commands a person finishes

For these the MCP starts the step and a person completes it on a page. No credential passes through a tool.

| CLI | MCP tools | What the person does |
| --- | --- | --- |
| `agent app connect` | `integrations_add`, `connect_requests_create`, `connect_requests_get` | Signs in to the app from a single-use link. An app that needs no account is added with `integrations_add` alone. |
| `agent connect` | `connect_requests_create`, `connect_requests_get`, `integrations_add`, `surfaces_get` | Finishes the surface, MCP server, or app sign-in from a single-use link. |
| `agent mcp connect` | `connect_requests_create`, `connect_requests_get` | Signs in at the MCP server's own consent screen from a single-use link. |
| `agent secret set` | `console_links_get`, `secrets_list` | Sets the value on the agent's Secrets page; `secrets_list` confirms the new name. |
| `agent surface linear manifest get` | `console_links_get` | Reads the manifest on the console's Linear setup page. |
| `agent surface linear reconnect` | `connect_requests_create`, `connect_requests_get`, `surfaces_get` | Re-enters the Linear app details and approves in Linear from a single-use link. |
| `agent surface phone purchase` | `console_links_get` | Buys the number in the console's phone dialog; `surfaces_get` confirms it. |
| `agent surface phone release` | `console_links_get` | Releases the number in the console's phone dialog. |
| `agent surface phone search` | `console_links_get` | Searches for numbers in the console's phone dialog. |
| `agent surface slack manifest get` | `connect_requests_create`, `connect_requests_get` | Uses the Slack connect page, which creates the app or takes the credentials of an existing one. |
| `orchestration secret set` | `orchestration_shared_get` | Sets the value on the console page `orchestration_shared_get` returns; the same tool confirms the new name. |
| `token create` | `console_links_get` | Creates the token on the console's API keys page. It is shown once and never passes through a tool. |
| `token list` | `console_links_get` | Reads tokens on the console's API keys page. |
| `token rename` | `console_links_get` | Renames the token on the console's API keys page. |
| `token revoke` | `console_links_get` | Revokes the token on the console's API keys page. |

## Commands with no MCP tool

| Commands | Why |
| --- | --- |
| `login`, `logout`, `whoami`, `token clear` | They act on the session saved on the person's machine. The MCP signs in through its own OAuth flow. |
| `link`, `unlink`, `sync`, `agent use`, `orchestration use`, `telemetry enable`, `telemetry disable`, `telemetry status` | Local folder or local settings; a hosted server has neither. |
| `agent init`, `orchestration init`, `benchmark init`, `benchmark validate` | They write or check local files without calling the cloud. |
| `agent env`, `run` | They handle a local file of secret values. |
| `agent unpack`, `skill add`, `skill update`, `skill list`, `skill remove`, `template onboard`, `template list`, `template remove` | They change or list a local harness. The cloud forms have tools: `skills_attach`, `skills_detach`, and `agents_create` with `registry_template_ref`. |
| `skill publish`, `template pack`, `template publish` | They pack a local folder for the registry. |
| `mcp add`, `mcp check` | They edit or probe local configuration. The cloud write is `mcp_servers_upsert`; `mcp_servers_list` shows each server's sign-in state. |
| `agent mcp search`, `agent tool list`, `agent tool call` | No tool yet. |
| `agent app context create` | It returns a credential. `integration_contexts_end` ends one. |
| `benchmark result export` | It writes a zip to a local file. `benchmark_results` returns scores and diagnoses as JSON. |
| `agent open`, `ui` | They open a browser or a full-screen terminal app on the person's machine. |
| `decide` | It reads local files and signs in to another service with a task key. |

For these, use the CLI when the session has a shell, or give the human the console steps. The primitive skill for each area has both.
