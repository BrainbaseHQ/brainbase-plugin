Source: https://docs.brainbaselabs.com/cli/reference/orchestration-manifest; https://docs.brainbaselabs.com/cli/concepts/orchestrations
Source: brainbase --help --json, @brainbase-labs/cli 0.70.5 (current command names; what `orchestration push` and `status` cover)
Snapshot: 2026-12-01

# `brainbase-orchestration.yaml` field by field

## Contents

- Folder layout and identity
- Full example
- `orchestration`
- `self_delegation_concurrency_limit`
- `members`
- `edges` (and self-edges)
- `triggers`
- Drift, push, and conflict rules

`brainbase-orchestration.yaml` is the committed source of truth for an orchestration's members, handoff edges and schedule triggers. What an orchestration is, app and webhook triggers, shared secrets, MCP servers, and memory: `brainbase-orchestration`. Commands: `references/commands-orchestration.md`.

## Folder layout and identity

```text
orchestration/
  brainbase-orchestration.yaml
  .brainbase/                       # orchestration-link.json, orchestration-sync-state.json
  agents/
    janitor/
      brainbase.agent.yaml
      .brainbase/
```

Every `members[].slug` must match a folder under `agents/`, and before `orchestration create` or `push` each member folder must hold a claimed agent with local link state. The orchestration id and revision live under `.brainbase/`, not in the manifest. `brainbase orchestration init` writes a starter (`--full` documents every block); `orchestration create` (with no name) claims an unlinked manifest; `orchestration pull <id>` creates both the manifest and the link state.

## Full example

```yaml
schema: 1
orchestration:
  name: Daily PR Janitor
  description: Closes stale PRs and reports the results
  credit_limit: 10
members:
  - slug: janitor
    name: PR Janitor
edges: []
triggers:
  - type: schedule
    node_id: 2d92a515-6f69-4e1e-9ba3-193de84151f4
    is_active: true
    config:
      cron_expression: "0 9 * * *"
    to:
      - agent: janitor
        description: Run the daily stale-PR pass
```

## `orchestration`

| Field | Type | Notes |
| --- | --- | --- |
| `schema` | integer, required | Must be `1`. |
| `orchestration.name` | string, required | Display name, non-empty. |
| `orchestration.description` | string, optional | Short description. |
| `orchestration.icon` | string, optional | Icon identifier round-tripped from the cloud. |
| `orchestration.icon_color` | string, optional | Icon color round-tripped from the cloud. |
| `orchestration.credit_limit` | number, optional | Orchestration credit limit. |

## `self_delegation_concurrency_limit`

A top-level key, a positive integer or `null`. It is accepted and stored, and pull and push round-trip it (removing a previously pulled value clears it), but it has no effect: the limit for a new self-delegation tree comes from the member agent's own `self_delegation_concurrency_limit` in `brainbase.agent.yaml`, or the global default of 4. `orchestration pull` refuses to overwrite an unpublished concurrency edit in the orchestration or any linked member manifest; push the edit first, or use `orchestration pull --force` to discard it.

## `members`

| Field | Notes |
| --- | --- |
| `members[].slug` | Required. Stable local alias; must match the directory under `agents/`; used by edges and triggers. |
| `members[].name` | Optional display label. The member's own agent manifest remains authoritative. |

`orchestration push` applies the same rules as `agent push` to every member. A member declaring a reserved block (`commands`, `hooks`, `files`) makes the whole run refuse before the first member is pushed; any member push failure stops the graph update, so a successful push means every member made it. An agent can belong to one orchestration at a time (a second add fails with 409). Add a member from the terminal with `brainbase orchestration agent create` (a new agent, in the folder) or `brainbase orchestration agent add` (an existing agent, on the cloud record).

## `edges`

| Field | Notes |
| --- | --- |
| `edges[].from` | Required member slug. Matching `from` and `to` declares a self-edge, allowed when self-delegation is enabled for the organization (`self_edge_disabled` otherwise). Decision-node self-routes are not allowed. |
| `edges[].to` | Required member slug. |
| `edges[].description` | Optional handoff description. |
| `edges[].payload_schema` | Optional JSON Schema for the handoff payload, including on a self-edge; the server validates it. A schema with properties exposes a `payload` argument, required when the schema declares required fields; empty or property-less schemas expose none. |
| `edges[].settings` | Optional free-form edge behaviour settings (including task-permission options from the app). Preserved by pull and push, e.g. `max_handoffs: 2`. Self-delegation tools are fixed: peer list, read, and message toggles here do not control them. |

Each outgoing edge becomes a `create_task_for_<recipient>` tool on the orchestration MCP server inside the member's sandbox.

Self-edge example (CLI 0.58.0 or later). The self-edge grants permission to start managed children; it does not start them automatically. Start a new task after adding it.

```yaml
schema: 1
orchestration:
  name: Research
members:
  - slug: researcher
edges:
  - from: researcher
    to: researcher
    description: Split independent research questions across copies of yourself.
    payload_schema:
      type: object
      properties:
        question: {type: string}
        depth: {type: string, enum: [quick, thorough]}
      required: [question]
```

The same edge can be written from the terminal with `brainbase orchestration self-loop set [member]` and removed with `brainbase orchestration self-loop remove [member]`. The member's `brainbase.agent.yaml` can declare `runtime_mode: auto`. Removing a self-edge blocks new children without removing their read or Stop controls. A self-loop task tree that is not stopped yet blocks deleting its tasks, agent, or orchestration with `enrollment_retained`.

## `triggers`

The manifest reference documents schedule triggers as the writable kind: app and other non-schedule triggers may appear after a pull as read-only context, and it says push reconciles schedule triggers only. The 0.70.5 CLI describes `orchestration push` and `orchestration status` as covering "schedule and webhook triggers, decisions and metadata", but no source documents manifest fields for webhook triggers or decisions, so do not author them by hand: manage app and webhook triggers with `brainbase orchestration trigger …`, decisions with `brainbase orchestration decision get|set`, and pull afterwards.

| Field | Notes |
| --- | --- |
| `triggers[].type` | Required. `schedule` for a CLI-managed trigger. |
| `triggers[].node_id` | Required stable trigger-node UUID, unique. |
| `triggers[].is_active` | Optional; defaults to `false` when omitted. |
| `triggers[].config.cron_expression` | Required standard five-field cron expression. |
| `triggers[].config.configured_props` | Optional integration-specific schedule configuration, preserved when present. Author fields only when the trigger provider documents them. |
| `triggers[].to[].agent` | Required member slug started by this trigger. |
| `triggers[].to[].description` | Optional description passed with the trigger edge. |
| `triggers[].to[].payload_schema` | Optional JSON Schema for the trigger payload. |

Schedule config is normalized to `cron_expression` plus non-empty `configured_props`; other runtime-only config keys are not written back. Schedules belong to orchestrations: a scheduled single agent is an orchestration with one member. Schedule-trigger writes need the MAS `/v2/cli` control plane. A schedule can also be added or changed on the cloud record with `brainbase orchestration schedule set <cron>` (5-field cron, in UTC); pull afterwards so the file agrees.

## Drift, push, and conflict rules

- `orchestration status` compares local and cloud membership; edge description, payload schema and settings; schedule node id, active state, normalized config and target edges; and reports member revision drift, missing local member checkouts, and cloud revision drift even when the modeled graph still matches.
- `orchestration push` refuses and names each conflict when the cloud holds schedule triggers this checkout never pulled or edited since, or when `name`, `description`, `icon`, `icon_color` or `credit_limit` changed on both sides. `orchestration pull` takes the cloud's side; `orchestration push --force` takes the file's (the 0.70.5 wording: it deletes cloud triggers and decisions this folder has never seen and overwrites cloud-side edits to `name`, `description`, `icon`, `icon_color`, and `credit_limit`; the docs add that a field only the cloud changed is never reverted). `--force` covers the graph only; a member's own conflict is settled with `agent push --force` in that member's folder.
- `--graph-only` updates the graph without the per-member push.
- Status reports self-edge description, payload, and settings drift. Pull before pushing cloud graph changes; a stale baseline cannot silently remove a self-edge it has never seen.
- Over the API, `PUT /orchestrations/{orch_id}` is a partial update except `members` and `edges`, which are whole-replace; `base_revision` gives conflict protection (`references/control-plane-api.md`).
