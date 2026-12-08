Source: the Brainbase MCP's own tool list (`tools/list` at https://api.brainbaselabs.com/mcp), read 2026-12-01
Source: https://docs.brainbaselabs.com/docs/mcp
Source: BrainbaseHQ/brainbase-mcp 0.1.2, skills/brainbase-mcp/reference.md and skills/brainbase-mcp/SKILL.md
Source: changelog 2026-07-22 "Brainbase MCP: Manage Your Agents from Claude Code and Codex"; later "Developer Updates" entries tagged MCP
Snapshot: 2026-12-01

# Brainbase MCP tool inventory

## Contents

- How to read this file
- Where the sources disagree
- Discovery, teams, and account
- Agents and settings
- Agent versions
- Registry packages and components
- Secrets
- Apps (integrations)
- Surfaces
- Hand-offs to a person
- Evals
- Benchmarks (beta)
- Orchestrations
- Triggers and decisions
- What an orchestration shares
- Tasks
- Task trees and the Board
- Files
- Machines
- Interfaces
- Designs
- What has no tool

## How to read this file

Tool names below come from the server's own tool list on the snapshot date. The tool list your client has connected is the authority: if a name here is missing there, do not call it, and if a tool exists there that is not here, read its schema and use it. MCP clients often prefix names (`mcp__brainbase__agents_list`); match on the final segment.

Markers in the Needs column:

- **rev**: supply `expected_revision` from a read made immediately before the call. Which revision (the agent's, the eval's, the orchestration's) is in `safety-contract.md`.
- **key**: pass a caller-generated `idempotency_key`.
- **confirm**: needs the user's explicit confirmation, and usually a field that repeats an exact name or id.
- **bill**: the call can start work that spends credits.
- **dry**: accepts `dry_run`; run it first.

A tool that answers `not_enabled` names a feature that is switched off for the account, not a missing record. Say so and stop.

## Where the sources disagree

| Topic | Docs page | Package 0.1.2 | Live tool list | What to do |
| --- | --- | --- | --- | --- |
| Tool count and areas | Describes the launch contract: organizations and teams, agents, versions, templates, skills, MCP servers, playbooks, evals, orchestrations, schedules, and tasks. | Lists the same families minus agent versions. | Also has tools for secrets, apps, surfaces, benchmarks, interfaces, designs, files, machines, triggers, decisions, billing, members, models, and feedback. | Do not quote a count. Use the connected tool list. |
| Publish reach | The changelog says MCP sign-in keeps publishing and administrative actions out of reach. | Silent. | `interfaces_publish` and `benchmarks_publish` exist; publishing a skill or template to the registry has no tool. | Say which kind of publishing the user means. |

## Discovery, teams, and account

| Tool | Does | Needs |
| --- | --- | --- |
| `orgs_list` | Lists the organizations the signed-in user can see. | |
| `teams_list` | Lists teams in an organization (`org_id`). A team's id is the `group_id` that creates need. | |
| `teams_create` | Creates a team in an organization; owner or admin only. A name already in use is refused with `409`, so after an unconfirmed create read `teams_list` instead of creating again. | |
| `teams_update` | Renames a team or changes its description or icon. The default General team cannot be renamed. | |
| `teams_delete` | Deletes a team and every orchestration in it; its agents are kept, outside the team. Send `confirm_name` equal to the team's exact name. | confirm |
| `members_list` | Lists people in an organization by email, name, and role. Owners and admins see everyone; others see owners, admins, and their own teams. | |
| `models_list` | Lists every active model with its provider and `default_for` (the runtime kinds that default to it). | |
| `billing_get` | Returns the paying wallet's remaining credits and the Billing page link. Payment happens on that page, not through a tool. `team_id` reads a team's credits. | |
| `feedback_submit` | Sends the user's own words to the Brainbase team (`category`, `message`). Never include secrets. Ten an hour per person. | |

## Agents and settings

| Tool | Does | Needs |
| --- | --- | --- |
| `agents_list` | Lists agents the user can reach, optionally in one team. Each agent's `orchestration` field names the orchestration it belongs to. | |
| `agents_get` | Reads one agent with its configuration, `revision`, and `orchestration`. | |
| `agents_get_revision` | Returns only the current `revision`; a cheap re-read before a write. | |
| `agents_create` | Creates an agent from `title`, `group_id`, and `instructions`, or from `registry_template_ref`. Optional `runtime_kind`, `runtime_mode`, `machine_kind`, `default_model`, `description`, `entrypoint`, `self_delegation_concurrency_limit`. Omitted runtime settings use server defaults, which pick a free model for an account that has not paid. | key |
| `agents_update` | Changes supplied fields only: `title`, `description`, `instructions`, `runtime_kind`, `runtime_mode`, `default_model`, `entrypoint`, `memory_enabled`, `browser_enabled`, `shared_folder_enabled`, `self_delegation_concurrency_limit`. | rev |
| `instructions_update` | Replaces the full instruction text and nothing else. | rev |
| `agents_delete` | Deletes the agent for good. Send `confirm_name` equal to the agent's exact title. | rev, confirm |
| `agent_warm_sandboxes_get` | Reads how many booted sandboxes the agent keeps ready (0 to 3) and how many are ready now. Not on every account yet. | |
| `agent_warm_sandboxes_set` | Sets that count. Each idle sandbox bills at the running rate. Refused for GPU, pinned, shared-folder, or non-Daytona agents, and above the plan's limit. | confirm, bill |

A runtime change applies to future tasks; existing tasks keep the runtime they were created with. After creating an agent, offer to run a first task with `tasks_create`.

## Agent versions

| Tool | Does | Needs |
| --- | --- | --- |
| `agent_versions_list` | Lists recorded versions, newest first; `version_number` finds `vN`. An item's `id` is the `version_id` the other tools take. | |
| `agent_versions_get` | Reads one version's number, label, summary, author, and pin state. It does not return the configuration. | |
| `agent_versions_diff` | Shows what changed in one version against the one before it, or against `from_version_id`. Secrets appear by name only. | |
| `agent_versions_label` | Replaces a version's label and description together; pass back the one you are not changing. | |
| `agent_versions_restore` | Overwrites the agent's configuration with a recorded version. Send `confirm_version_number` equal to that version's number. | confirm, dry |
| `agent_versions_pin` | Makes new tasks run one version. Send `confirm_version_number`, and `expected_version_id` (the current pin, or null) so a pin someone else changed is refused with `409`. | confirm |
| `agent_versions_unpin` | Removes the pin. Send `confirm_version_number` equal to the pinned version's number. | confirm |

## Registry packages and components

| Tool | Does | Needs |
| --- | --- | --- |
| `templates_search`, `templates_get` | Find and inspect a registry template before `agents_create` with `registry_template_ref`. Report any compatibility warnings returned. | |
| `skills_search`, `skills_get` | Find and inspect a registry skill by `creator` and `slug`. | |
| `skills_attach` | Attaches that exact package to an agent; `version` is optional. | rev |
| `skills_detach` | Detaches the exact attached package. | rev |
| `mcp_servers_list` | Lists an agent's own MCP servers and whether each needs sign-in. Never returns credential values. | |
| `mcp_servers_upsert` | Adds or changes one server by `name`. A new server needs `url` (remote) or `command` with `args` (local); omitted fields keep their values. `header_refs` and `env_refs` point at the agent's secrets by `${NAME}`. Changing the URL drops every stored header and environment value: resend the `${NAME}` references in the same call. | rev |
| `mcp_servers_remove` | Removes one server by `name`. | rev |
| `playbooks_list` | Returns the agent's active playbooks and the agent's `revision`. | |
| `playbooks_upsert` | Creates a playbook (`title`, `description`, `icon`, `body`) or updates one when `playbook_id` is sent. | rev, key |
| `playbooks_archive` | Archives one playbook. Send `confirm_name` equal to its exact title. | rev, confirm |

## Secrets

No tool carries a secret's value in either direction.

| Tool | Does | Needs |
| --- | --- | --- |
| `secrets_list` | Lists an agent's secret names. A name an orchestration supplies carries `inherited_from`. | |
| `secrets_remove` | Removes one of the agent's own secrets; an MCP server that references it stops authenticating. Send `confirm_name` equal to the key. | rev, confirm |

To set or change a value, give the person the page from `console_links_get` with job `secret_value`, then confirm the new name with `secrets_list`.

## Apps (integrations)

Changing apps and rules needs the agent's owner or a team admin; `integrations_list` returns `can_manage`.

| Tool | Does | Needs |
| --- | --- | --- |
| `integrations_search` | Finds an app in the catalog by name; returns its slug and whether it needs an account. | |
| `integrations_list` | Lists an agent's apps, their connected accounts and health, and each app's rule. | |
| `integration_actions_list` | Lists an app's actions (up to 100) with the rule on each and the key `integration_rules_set` takes. | |
| `integrations_add` | Adds an app. One that needs no account is installed. One that needs an account answers `account_required` and adds nothing: start a connect request of kind `app`. | |
| `integration_rules_set` | Sets `allow`, `ask`, or `deny` on an app or one action. `allow` needs `confirm_allow` equal to the app, or `app.action`. A rule cannot be deleted; set another effect. | rev, confirm for allow |
| `integrations_remove` | Removes an app, or disconnects its account for everyone using the agent. Send `confirm_app`, and `confirm_account` for an account. | confirm |
| `integration_contexts_end` | Ends a standalone integration context, so the outside program using it loses access. Send `confirm_context_id`. No tool creates a context, because creating one returns a credential. | confirm |

## Surfaces

| Tool | Does | Needs |
| --- | --- | --- |
| `surfaces_list` | Shows which of chat, Slack, meetings, GitHub, Linear, and phone an agent is connected to. | |
| `surfaces_get` | Reads one surface: connection, settings, and allowed values. Also the read that confirms a connect request or console page worked. | |
| `surfaces_configure` | Changes settings on exactly one surface (`chat`, `slack`, `meeting`, `github`, `linear`, or `phone`); pass only the fields to change. Chat is switched on here. A value that widens what the agent may do must be listed in `confirm_widening`. Returns `agent_revision`. | confirm for widening |
| `surfaces_disconnect` | Disconnects chat, Slack, meetings, or GitHub. Send `confirm_surface` equal to `surface`. Linear and phone are left alone; the result carries the console page for them. | confirm |
| `meeting_calendar_set` | Gives an agent a calendar address, or sets `lead_time_minutes`. The bot joins meetings that invite the address, and meeting time uses credits. | bill |
| `phone_whitelist_update` | Adds one number to, or removes one entry from, the callers the agent's number accepts. Removing the last entry accepts every caller and needs `allow_all_callers`. | confirm for last entry |

Connecting Slack, GitHub, Linear, or meetings is a hand-off: see the next section. Buying, searching for, or releasing a phone number is done by the person in the console (`console_links_get`, job `phone_number`).

## Hand-offs to a person

Some steps need a sign-in, a consent screen, or a secret value. A tool starts them and a person finishes them.

| Tool | Does | Needs |
| --- | --- | --- |
| `connect_requests_create` | Starts a connection for an agent. `kind` is `mcp`, `slack`, `github`, `linear`, `meeting`, or `app`; `target` names the server or app for `mcp` and `app`. Returns a single-use link good for ten minutes. Every call mints a new link. | |
| `connect_requests_get` | Reads how a request ended: `pending`, `opened`, `connected`, `failed`, or `expired`. | |
| `console_links_get` | Returns the console page for a `job` no tool can carry: `secret_value`, `mcp_server_credential`, `tokens`, `linear_app`, `phone_number`, or `benchmark_import`. The result says what the person does there, which tool confirms it, and what cannot be confirmed. Every job except `tokens` needs `agent_id`. | |

Give the person the link, poll `connect_requests_get`, then confirm with the read the result names (`surfaces_get`, `mcp_servers_list`, `integrations_list`, `secrets_list`). Say what cannot be confirmed.

## Evals

| Tool | Does | Needs |
| --- | --- | --- |
| `evals_list`, `evals_get` | Read an agent's evals. Archived ones are listed only with `include_archived`. | |
| `evals_create` | Creates one eval (`slug`, `criteria`, `judge_type`, `output_shape`, `enabled`). It does not run until `evals_run`. | key |
| `evals_update` | Changes supplied fields only, with the eval's own revision. | rev |
| `evals_delete` | Deletes one eval. Send `confirm_name` equal to its exact slug. | rev, confirm |
| `evals_run` | Starts a task for one enabled eval against a `prompt`. Optional `title`, `default_model`. | key, bill |
| `evals_results` | Reads verdicts for an agent, optionally for one `task_id`. | |

## Benchmarks (beta)

Benchmarks are enabled by request. Write tools take `expected_version`, the `version` that `benchmarks_get` returns.

| Tool | Does | Needs |
| --- | --- | --- |
| `benchmarks_list`, `benchmarks_get` | Find and read benchmarks. `include_manifest` returns the draft manifest; `revision_id` returns a published revision's manifest. | |
| `benchmarks_create` | Creates a draft benchmark from a manifest. A manifest with bundled files is refused: import those in the console. | key |
| `benchmarks_import_hf` | Builds a benchmark from a public Hugging Face dataset. Call with `preview: true` first, show the manifest, then repeat with `preview: false`, a key, and the preview's commit and two digests as the `expected_` arguments. | key |
| `benchmarks_update` | Replaces the whole draft manifest. Read, edit, and send back with the version from that read. | version |
| `benchmarks_publish` | Publishes the draft as a new immutable revision. | version, key |
| `benchmarks_archive` | Archives or restores a benchmark. Nothing is deleted. | version |
| `benchmark_revisions_list` | Lists published revisions, newest first. | |
| `benchmark_runs_plan` | Plans and prices a run on a published revision (`variants`, `case_keys`, `repetitions`, `concurrency`, `label`). Spends nothing. Returns `cost_estimate`, `plan_id`, and `expires_at`. | key |
| `benchmark_runs_start` | Starts a planned run. Show the plan's `cost_estimate` first. Repeating a `plan_id` returns the same run. | bill |
| `benchmark_runs_get` | Polls one run by `run_id`, or lists the agent's runs. A paused run waits for `benchmark_runs_resume`. | |
| `benchmark_runs_cancel` | Stops a run; unfinished case runs are dropped. Send `confirm_run_id`. | confirm |
| `benchmark_runs_resume` | Requeues a paused run. Resolve its `paused_reason` first. Send `confirm_run_id`. | confirm, bill |
| `benchmark_results` | Reads a run's scores by `run_id`, or a benchmark's history and baselines by `benchmark_id`. `include_diagnoses` adds per-case diagnoses. | |
| `benchmark_attempts_get` | Reads one attempt: state, failure, check results, and file metadata. Transcripts and file contents are not served. | |
| `benchmark_baselines_set` | Sets or clears (`clear: true`) the result later runs of a variant are compared against. | |

Importing a benchmark from a local file is a console step (`console_links_get`, job `benchmark_import`). Exporting a run's results as a zip has no tool.

## Orchestrations

| Tool | Does | Needs |
| --- | --- | --- |
| `orchestrations_list` | Lists orchestrations in one team. | |
| `orchestrations_get` | Returns members, edges, schedules, webhook triggers, decision nodes, and `revision`. | |
| `orchestrations_create` | Creates one in a team (`group_id`, `name`, `description`, optional `members`, `edges`, `triggers`, `credit_limit`). To turn an existing agent into an orchestration, pass that agent as the only member. | key |
| `orchestrations_update` | Changes metadata: name, description, icon, `credit_limit`, `self_delegation_concurrency_limit`, and `memory_enabled`, which switches the members' shared memory. | rev |
| `orchestrations_delete` | Deletes the orchestration. Send `confirm_name` equal to its exact name. | rev, confirm |
| `orchestration_members_add`, `orchestration_members_remove` | Add or remove one member agent. Removing also removes dependent edges and schedule links; the dry run lists them. | rev, dry |
| `orchestration_edges_upsert`, `orchestration_edges_remove` | Add, change, or remove one directed edge (`from_agent_id`, `to_agent_id`, `description`, `payload_schema`, `settings`). An edge from an agent to itself is a self-loop. | rev, dry |

An agent can be a member of one orchestration at a time. Pick members whose `orchestration` field in `agents_list` or `agents_get` is null; one already in another orchestration is refused until it is removed there.

## Triggers and decisions

| Tool | Does | Needs |
| --- | --- | --- |
| `schedules_upsert` | Adds or changes one schedule by `node_id` (`schedule_kind`, `cron_expression` or `run_at`, `timezone`, `is_active`, `edges`, `configured_props`). New schedules default to inactive. | rev |
| `schedules_remove` | Removes one schedule by `node_id`. | rev |
| `schedules_test` | Fires one saved schedule now. `trigger_id` is the schedule's persisted `id` from `orchestrations_get`, not its `node_id`. | rev, bill |
| `webhooks_upsert` | Adds or changes one webhook trigger by `node_id` (`is_active`, `public`, `edges`). A new trigger starts inactive with its URL closed. Opening the URL, or switching on or adding an agent to a trigger whose URL is open, needs `confirm_public`. No tool returns the URL; the person reads it in the console. | rev, confirm for public |
| `webhooks_remove` | Removes one webhook trigger; its URL stops working. Send `confirm_node_id`. | rev, confirm |
| `webhooks_fire` | Fires one active webhook trigger now with an optional `payload`; an inactive trigger is refused. Repeating a key within 24 hours starts nothing new. Find the runs with `tasks_list` for each agent in `dispatched_agent_ids`. | key, bill |
| `app_trigger_catalog_search` | Finds an app event that can start an orchestration's agents, by words in `q` or by `app`; `trigger_key` reads one trigger's props. | |
| `app_triggers_list` | Lists an orchestration's app triggers; with `trigger_id`, what one fired and any dispatch error. | |
| `app_triggers_upsert` | Adds an app trigger (`trigger_key`, `configured_props`, `edges`, `account_id`), or with `trigger_id` switches its `state` off, to test, or live. With no account for the app it adds nothing and returns `account_required` with a single-use link. Adding is not idempotent: after an unconfirmed add, read `app_triggers_list`. | bill when live |
| `app_triggers_test` | Fires an app trigger once with its latest event, or with `event`. Answers `no_event` when none exists. Not idempotent. | bill |
| `app_triggers_remove` | Removes an app trigger and its deployment. Send `confirm_trigger_id`. | confirm |
| `decisions_upsert` | Adds or changes one decision node: a model answers one question about a trigger's payload and only the chosen answer's routes start (`name`, `model`, `instructions`, `answers`, `confidence_threshold`, `from_trigger_node_ids`, `routes`). | rev |
| `decisions_remove` | Removes one decision node. Send `confirm_name` equal to its name. | rev, confirm |

## What an orchestration shares

| Tool | Does | Needs |
| --- | --- | --- |
| `orchestration_shared_get` | Reads what every member gets: shared MCP servers, the names of shared secrets, and whether members share one memory. Also returns `set_secret_at`, the console page where a person sets a shared secret's value. | |
| `orchestration_mcp_servers_upsert` | Adds or changes a shared MCP server by `name`. Headers and environment variables are `${NAME}` references to shared secrets; a literal value is refused. | |
| `orchestration_mcp_servers_remove` | Stops sharing a server. Send `confirm_name`. | confirm |
| `orchestration_secrets_remove` | Removes a shared secret. Refused while a shared MCP server references it. Send `confirm_name`. | confirm |

## Tasks

| Tool | Does | Needs |
| --- | --- | --- |
| `tasks_create` | Creates a task from one `prompt` and runs it by default; `auto_run: false` keeps a draft. Optional `title`, `default_model`, `agent_version`, `interface_id`, `parent_task_id`, `metadata` (labels). | key, bill |
| `tasks_list` | Lists the user's tasks, optionally for one agent, one interface, or given labels. | |
| `tasks_get` | Reads identity, status, labels, and `machine_id`. While status is `need_more_info`, `waiting_on` says whether the task waits for a follow-up or an approval. | |
| `tasks_update` | Renames a task, merges labels (`metadata_set`, `metadata_unset`), or picks the model for its next turn (`model`, or `clear_model` to follow the agent's default). | |
| `tasks_followup` | Sends one user message. `run: true` starts a turn or queues the message for a busy task; `input_status` says where it stands. Supply `input_id` so a retry cannot add it twice. | bill |
| `tasks_interrupt` | Stops active work on a task. | |
| `tasks_events` | Reads task activity as event types with sanitized details. Page with `cursor`. | |
| `tasks_delete` | Deletes one task and removes its sandbox. Send `confirm_name` equal to the task's exact title, or its id when it has no title. A running task is refused: stop it first. | confirm |

Only a free model on the standard sandbox runs without credits, within a daily allowance. On a `402` or `429`, show the user the message word for word; a `402` carries `billing_url`. If a result has `model_notice`, show its message.

## Task trees and the Board

A self-loop task can start copies of itself; they form a tree and share a Board. These answer `not_enabled` where self-delegation is off.

| Tool | Does | Needs |
| --- | --- | --- |
| `tasks_tree` | Shows where a task sits in its tree, how many tasks are under it, and one page of its direct children. | |
| `tasks_stop_tree` | Stops a task and everything under it; the tasks are kept. A task outside a tree is refused with `not_enrolled`: use `tasks_interrupt`. | |
| `board_get` | Reads the Board's recent posts and the tree's tasks; `post_id` reads one post and its deliveries. | |
| `board_posts_create` | Posts as the person. `kind` update is a note every task can read. An instruction starts a turn in the tasks named by `to` or by `selector`, never both. | key, bill for instructions |

## Files

Text only. A file that is too large or not text needs the `brainbase` CLI; the refusal names the command.

| Tool | Does | Needs |
| --- | --- | --- |
| `task_files_list`, `task_files_read` | List a folder of a task's workspace, or read one text file. A task whose sandbox is gone or not started answers why. | |
| `task_files_write` | Writes one text file into a task's workspace. | |
| `task_files_delete` | Deletes a file or folder. Send `confirm_path`; a folder that is not empty also needs `recursive`. | confirm |
| `shared_files_list`, `shared_files_read` | List or read an agent's shared folder, the files every task of the agent can reach. | |
| `shared_files_write` | Writes one text file into the shared folder. | |
| `shared_files_delete` | Deletes a file, or a folder with everything in it; running tasks lose it too. Send `confirm_path`. | confirm |

## Machines

| Tool | Does | Needs |
| --- | --- | --- |
| `machines_list` | Lists the sandboxes the user's tasks run on and which still bill. Live ones only unless `include_dead`. | |
| `machines_remove` | Tears down one sandbox; anything not saved out of it is lost. Send `confirm_machine_id`. A machine whose task is running needs `allow_running_task`. A Modal machine is refused: delete its task with `tasks_delete`. | confirm |

## Interfaces

| Tool | Does | Needs |
| --- | --- | --- |
| `interfaces_list`, `interfaces_get` | Find and read interfaces: audience, what is live, the draft version, and the build conversation. | |
| `interfaces_create` | Creates an interface on an agent (`name`, `slug`). Nobody can open it until `interfaces_set_access` says who can. | key |
| `interfaces_set_access` | Sets the audience: `audience_mode` `org`, or `users` with `user_ids` from `members_list`. A change that widens needs `confirm_name`. | confirm for widening, dry |
| `interfaces_update` | Renames an interface or sets `share_agent_threads`, which shows every viewer every conversation on the agent and needs `confirm_name`. | confirm for sharing |
| `interfaces_set_address` | Moves the interface to a new `slug`; the old address redirects. Send `confirm_name`. | confirm |
| `interfaces_archive` | Archives (`archived: true`) or restores an interface. Send `confirm_name`. | confirm |
| `interface_history_list` | Lists `versions`, `builds`, or `releases` by `kind`. | |
| `interface_source_get` | Lists the source files and `source_revision`, or reads one text file up to 256 KB with `path`. | |
| `interfaces_upload_source` | Commits changed and deleted source files against a `source_revision`. | key |
| `interfaces_rebuild` | Builds the draft or one source version again without a conversation. Returns an `operation_id`. | key |
| `interfaces_preview` | Serves the interface from a build conversation's sandbox at `preview_url`. Waking the sandbox uses credits. While `state` is `starting`, call again. | bill |
| `interfaces_publish` | Publishes a succeeded build to everyone who can open the interface. Send `build_id` and `confirm_name`. | key, confirm |
| `interfaces_rollback` | Makes an earlier release live again as a new release. Send `release_id` and `confirm_name`. | key, confirm |
| `operations_get` | Polls a build, publish, or generation by `operation_id` until `succeeded` or `failed`. | |

To build in a conversation, call `tasks_create` with `interface_id`, poll the task with `tasks_get`, then read `interfaces_get` with that `task_id`. A conversation returns no `operation_id`; find its succeeded build with `interface_history_list`, kind `builds`.

## Designs

| Tool | Does | Needs |
| --- | --- | --- |
| `designs_list`, `designs_get` | List an agent's designs (brand specs it follows when building anything visual) and read one. A large extracted design lists `available_sections`; supply `sections`. | |
| `designs_create` | Adds a design from `markdown` with a `name`, or extracts one from a `website`. Extraction may be charged and takes minutes; poll `designs_get`. | key, bill for extraction |
| `designs_delete` | Deletes one design. Send `confirm_name` equal to its exact name. | confirm |

## What has no tool

Do not invent a tool for any of these.

| Area | Why | Route |
| --- | --- | --- |
| Secret values, MCP server credentials, access tokens | A credential never passes through a tool. | `console_links_get`, then the confirming read |
| Sign-ins and consent screens for surfaces, MCP servers, and app accounts | Only a person can sign in. | `connect_requests_create` |
| Phone number search, purchase, and release; Linear app setup and disconnect | They run under the person's browser session. | `console_links_get` |
| Creating a standalone integration context | It returns a credential. | `brainbase` CLI |
| Publishing or installing registry skills and templates | They pack or change local folders. | `brainbase` CLI |
| Local folder work: manifests, link, sync, pull, and push | A hosted server has no folder. | `brainbase` CLI; the MCP makes targeted cloud writes instead |
| Memory tables and rows | No tool reads or writes them; `agents_update` and `orchestrations_update` only switch memory on or off. | Console Memory area |
| Threads and inline agent specs | Not exposed. | REST API |
| Roles, invitations, spend limits, buying credits | Not exposed. | Console |
| Files that are large or not text; a zip of benchmark results | Tools carry text only. | `brainbase` CLI |
| Brainbase workflows | Excluded from the MCP. | Not available |

`coverage-by-primitive.md` maps each skill to what the MCP reaches.
