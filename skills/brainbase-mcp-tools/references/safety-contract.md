Source: the Brainbase MCP's own tool list (`tools/list` at https://api.brainbaselabs.com/mcp), read 2026-12-01
Source: BrainbaseHQ/brainbase-mcp 0.1.2, skills/brainbase-mcp/SKILL.md (Operating contract) and skills/brainbase-mcp/reference.md (Revisions and idempotency; Conflict and error handling)
Source: https://docs.brainbaselabs.com/docs/mcp
Snapshot: 2026-12-01

# Writing safely through the Brainbase MCP

The MCP makes targeted writes guarded by revisions. These rules match the official package's operating contract, so an agent that has both skills loaded gets one set of rules.

## Contents

- The write loop
- Revisions
- Idempotency keys
- Dry runs and previews
- Confirmations
- Billable calls
- Polling
- Credentials and hand-offs
- Errors

## The write loop

1. Resolve exact IDs with discovery and list tools. Never guess an organization, team, agent, eval, orchestration, trigger, playbook, interface, or task.
2. Read the resource immediately before changing it.
3. Pass the `revision` from that read as `expected_revision`. Revisions are opaque: do not derive, increment, or reuse one.
4. Send only the fields the user asked to change. Use the targeted upsert and remove tools; never rebuild a whole collection to change one item.
5. Read back and check the requested state.
6. Leave adjacent cleanup, migration, and deletion alone unless the user asked. Create only the agents the user asked for.

## Revisions

| Resource | Revision comes from | Used by |
| --- | --- | --- |
| Agent | `agents_get`, `agents_get_revision`, `playbooks_list`, or the `revision` or `agent_revision` the previous write returned | `agents_update`, `instructions_update`, `agents_delete`, skill, MCP server, playbook, secret, and app-rule writes |
| Eval | `evals_get` or `evals_list`; the eval's own revision, not the agent's | `evals_update`, `evals_delete` |
| Orchestration | `orchestrations_get` | Member, edge, schedule, webhook, and decision writes, `orchestrations_update`, `orchestrations_delete`, `schedules_test` |
| Benchmark | `version` from `benchmarks_get`, sent as `expected_version` | `benchmarks_update`, `benchmarks_publish`, `benchmarks_archive` |
| Interface source | `source_revision` from `interface_source_get` | `interfaces_upload_source` |
| Interface audience and live release | `interfaces_get` | `expected_audience_revision` on `interfaces_set_access`; `expected_live_release_id` on `interfaces_publish` and `interfaces_rollback` |
| Agent pin | The pin as `agent_versions_list` showed it | `expected_version_id` on `agent_versions_pin` |

Every write to an agent changes its revision, so send writes to one agent one at a time. Calls sent together share a revision, and all but the first get `revision_conflict`. The same holds for an orchestration; a `webhooks_fire` also moves the orchestration revision.

## Idempotency keys

These tools take `idempotency_key`: `agents_create`, `playbooks_upsert`, `evals_create`, `evals_run`, `orchestrations_create`, `tasks_create`, `webhooks_fire`, `board_posts_create`, `interfaces_create`, `interfaces_upload_source`, `interfaces_rebuild`, `interfaces_publish`, `interfaces_rollback`, `benchmarks_create`, `benchmarks_import_hf` (when not a preview), `benchmarks_publish`, `benchmark_runs_plan`, and `designs_create`. `tasks_followup` uses `input_id` the same way.

Generate a unique key of 8 to 200 characters for each new intent. Reuse a key only to retry the identical request, so a retry after a timeout cannot create a second agent or start a second run.

Some tools are not idempotent and say so: `teams_create`, `app_triggers_upsert` when adding, and `app_triggers_test`. After an unconfirmed call to one of these, read the list before trying again.

## Dry runs and previews

| Tool | How to preview |
| --- | --- |
| `orchestration_members_add`, `orchestration_members_remove`, `orchestration_edges_upsert`, `orchestration_edges_remove` | `dry_run: true`, show removals and validation errors, re-read, then the same change with `dry_run: false` and the latest revision |
| `agent_versions_restore` | `dry_run: true` to review warnings |
| `interfaces_set_access` | `dry_run: true`, then show the user who is added and removed |
| `benchmarks_import_hf` | `preview: true`, then repeat with the preview's commit and digests |
| `benchmark_runs_plan` | The plan is the preview: it prices the run and spends nothing |

## Confirmations

Read the resource first and show the user the value you will send. Each of these needs the user's explicit yes.

| Action | What to send |
| --- | --- |
| `agents_delete`, `orchestrations_delete`, `teams_delete`, `designs_delete`, `decisions_remove` | `confirm_name` = the exact name or title |
| `evals_delete` | `confirm_name` = the eval's exact slug |
| `playbooks_archive` | `confirm_name` = the playbook's exact title |
| `tasks_delete` | `confirm_name` = the task's exact title, or its id when it has no title |
| `secrets_remove`, `orchestration_secrets_remove`, `orchestration_mcp_servers_remove` | `confirm_name` = the name being removed |
| `agent_versions_restore`, `agent_versions_pin`, `agent_versions_unpin` | `confirm_version_number` = the target version's number |
| `machines_remove` | `confirm_machine_id` |
| `task_files_delete`, `shared_files_delete` | `confirm_path` = the path |
| `webhooks_remove` | `confirm_node_id` |
| `app_triggers_remove` | `confirm_trigger_id` |
| `benchmark_runs_cancel`, `benchmark_runs_resume` | `confirm_run_id` |
| `surfaces_disconnect` | `confirm_surface` = the surface |
| `integrations_remove` | `confirm_app`, plus `confirm_account` for an account |
| `integration_contexts_end` | `confirm_context_id` |
| `interfaces_publish`, `interfaces_rollback`, `interfaces_archive`, `interfaces_set_address` | `confirm_name` = the interface's name |

A change that widens access, or what an agent may do, needs its own confirmation even though it deletes nothing:

| Change | What to send |
| --- | --- |
| `integration_rules_set` with `allow` | `confirm_allow` = the app, or `app.action` |
| `surfaces_configure` with a widening value | `confirm_widening` listing exactly the widening fields the call sets |
| `interfaces_set_access` that adds people | `confirm_name` |
| `interfaces_update` turning on `share_agent_threads` | `confirm_name` |
| `webhooks_upsert` opening a URL, or switching on or adding agents to an open one | `confirm_public` |
| `phone_whitelist_update` removing the last entry | `allow_all_callers` |
| `agent_warm_sandboxes_set` | The user's agreement to the count and the cost |

## Billable calls

| Call | When it spends credits |
| --- | --- |
| `tasks_create` | Runs by default; `auto_run: false` keeps a draft |
| `tasks_followup` | `run: true` |
| `evals_run` | Always; it starts a task and a judge |
| `schedules_test`, `webhooks_fire`, `app_triggers_test` | Always; each starts real runs on the trigger's edges |
| `app_triggers_upsert` | When the state is live: every event starts a task on every edge |
| `benchmark_runs_start`, `benchmark_runs_resume` | Always; show the plan's `cost_estimate` first |
| `board_posts_create` | When the post is an instruction; it starts a turn in the tasks it names |
| `interfaces_preview` | Waking the build sandbox |
| `designs_create` | Extracting from a website may be charged |
| `agent_warm_sandboxes_set` | Each idle warm sandbox bills at the running rate |
| `meeting_calendar_set` | Meeting time once the bot joins |

A free model on the standard sandbox (no GPU) runs without credits, within a daily allowance. Before any other run, tell the user which agent will run, with what prompt, and that it uses credits. Start only after they agree. Create schedules and triggers inactive unless the user asked for activation.

On a `402` or `429`, show the user the message, including any link, word for word, and do not retry until they have acted on it. A `402` carries `billing_url`; `billing_get` returns the same page and the credits left.

## Polling

No tool waits for long work; it returns an id.

| Work | Poll with |
| --- | --- |
| A task | `tasks_get`, then `tasks_events` |
| An interface built in a conversation (`tasks_create` with `interface_id`) | `tasks_get`, then `interfaces_get` with that `task_id` |
| An interface rebuild, publish, or generation that returned an `operation_id` | `operations_get` |
| A benchmark run | `benchmark_runs_get` |
| A connect request | `connect_requests_get` |
| A design extraction | `designs_get` |

## Credentials and hand-offs

- The MCP uses OAuth with the `mcp:all` scope, bounded by the user's own Brainbase access. Never put an API key, PAT, or session token in an MCP client's configuration, and never ask the user to paste one.
- Responses never contain credential values. Secrets are listed by name only.
- `mcp_servers_upsert` and `orchestration_mcp_servers_upsert` take `${NAME}` references to secrets in `header_refs` and `env_refs`; a literal credential value does not go through a tool.
- A value or sign-in only a person can supply goes through `console_links_get` or `connect_requests_create`. Give the person the link, then confirm with the read the result names and say what it cannot confirm.
- After MCP writes to an agent that also has a linked folder, tell a user of the `brainbase` CLI to run `brainbase agent pull` before their next push, so the push does not stop on a conflict.

## Errors

| Status or code | Meaning | Do |
| --- | --- | --- |
| `400`, `422` | The request does not match the live schema: IDs, cron, graph membership, eval shape, or a missing confirmation field. | Check the connected tool's schema and the IDs, then resend. |
| `401` | OAuth is missing or expired. | Have the user complete or refresh OAuth in their client. |
| `402` | Not enough credits. | Show the message and `billing_url`. Do not retry until the user has acted. |
| `403` | The user lacks access, or the credential is not a user-scoped `mcp:all` grant. | Check the user's role and team access. |
| `404` | The resource does not exist or is not visible. | Re-discover it with the list tools. |
| `409`, `revision_conflict` | The revision is stale, or a confirmation field does not match. | Re-read, rebuild only the requested change on the fresh state, retry once when the merge is unambiguous. Otherwise stop and show the conflict. |
| `429` | A limit was reached. | Show the message. Do not retry until the user has acted. |
| `not_enabled` | The feature is switched off for this account. | Say so; it is not a missing record. |
| `account_required` | An app needs a signed-in account before it can be added or trigger. | Start or pass on the connect link, poll, then call again. |

Never resolve a conflict by dropping `expected_revision`, by replacing unrelated state, or by switching to a whole-manifest `brainbase agent push`.
