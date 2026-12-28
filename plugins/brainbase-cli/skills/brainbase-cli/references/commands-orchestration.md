Source: brainbase --help --json, @brainbase-labs/cli 0.70.5
Source: https://docs.brainbaselabs.com/cli/commands/orchestration; https://docs.brainbaselabs.com/cli/concepts/orchestrations; https://docs.brainbaselabs.com/cli/reference/orchestration-manifest; https://docs.brainbaselabs.com/cli/reference/exit-codes
Snapshot: 2026-12-01

# `brainbase orchestration`

## Contents

- Two ways to work, and which orchestration a command acts on
- What spends credits and what is destructive
- Folder commands: `init`, `create`, `pull`, `push`, `status`
- Cloud record: `list`, `get`, `update`, `use`, `delete`
- `agent add|create|list|remove`
- `edge list|remove|set`
- `self-loop remove|set`
- `schedule list|test|remove|set`
- `trigger add|list|remove|test|fire|set`, `trigger catalog list|get`, `trigger run list`
- `decision get|set`
- `secret list|unset|set`
- `mcp add|list|remove`
- `memory status|enable|disable`
- Old names

What an orchestration is, how edges become handoff tools, and what triggers do: `brainbase-orchestration`. Manifest fields: `references/orchestration-manifest.md`.

## Two ways to work, and which orchestration a command acts on

1. From a folder. `brainbase-orchestration.yaml` plus one checkout per member under `agents/<slug>/`. `init`, `create` (claiming), `pull`, `push`, `status`, `agent create`, and `self-loop remove|set` work on the folder.
2. Directly on the cloud record. `get`, `update`, `agent add|list|remove`, `edge`, `schedule`, `trigger`, `decision`, `secret`, `mcp`, and `memory` take `--orchestration`, `-o <id|name>` and change the cloud at once. A change made this way is not in any folder; run `brainbase orchestration pull` before the next `push` from a folder.

When `--orchestration` is not given, the target is `BB_ORCHESTRATION`, then the linked folder, then the default set with `brainbase orchestration use`, then a picker at a terminal. `orchestration delete` is the exception: it must be named.

Every command takes the global flags `--json`, `--yes` (`-y`), `--help` (`-h`), and `--no-color`.

## What spends credits and what is destructive

- Starts real, billable runs: `orchestration schedule test`, `orchestration trigger test`, and `orchestration trigger fire`. A live schedule or app trigger also starts runs on its own once it is on. Confirm with the user first.
- Marked destructive by the CLI (each asks first; `--yes` skips the question): `delete`, `agent remove`, `edge remove`, `self-loop remove`, `schedule remove`, `schedule test`, `trigger remove`, `trigger test`, `decision set`, `secret unset`, `mcp remove`, and `memory disable`.
- Overwrites without being marked: `push --force` (deletes cloud triggers and decisions this folder has never seen) and `pull --force` (discards local concurrency edits).

## Folder commands

```bash
brainbase orchestration init --name "Support desk" --full
brainbase orchestration create                       # claim the manifest in this folder
brainbase orchestration pull <orchestration-id> --yes
brainbase orchestration status --json
brainbase orchestration push --graph-only --yes
```

| Command | Arguments and flags | Notes |
| --- | --- | --- |
| `orchestration init` | `--name <value>` (default: this folder's name); `--full` a commented template covering every block; `--minimal` the starter manifest (the default); `--force` overwrite an existing manifest. | Writes a starter `brainbase-orchestration.yaml` here and stops: offline, no login. `orchestration create` then claims it. `--json`: `{"path", "created", …}`. The starter has no members. |
| `orchestration create [name]` | `--org <id\|slug>` (asked when you are in several); `--team <id>` (its id alone is enough); `--description`, `-d <value>`; `--agent <id\|name>` add this agent as a member (repeatable); `--from-agent <id>` create it around this one existing agent; `--use` make it the default orchestration afterwards; `--from <dir>` claim that folder's manifest. | Three modes, below. |
| `orchestration pull [id]` | `id`: the orchestration (default: this folder's). `--harness <id>` harness for member folders written now (default `claude-code`); `--force` discard local concurrency edits in the root and member manifests. | Writes `brainbase-orchestration.yaml` and a folder per member under `agents/`, each pulled as `brainbase agent pull` would. In a linked folder it pulls that orchestration; otherwise supply `<id>`. |
| `orchestration push` | `--graph-only` only update members and edges, skipping the per-member push; `--force` settle every conflict in the file's favour. | Pushes every member folder as `brainbase agent push` would, then the graph: members, edges, schedule and webhook triggers, decisions, and metadata. |
| `orchestration status` | none | Shows what would push and what would pull: members, edges, schedule and webhook triggers, decisions, metadata, and each member's revision. `--json`: one report, each section with its push and pull sides. |

`orchestration create` modes:

- With a name: creates the orchestration in the cloud and prints it, in your only team or the one `--org`/`--team` name. Repeat `--agent` to add member agents.
- With `--from-agent <id>`: creates one whose only member is that agent, named after it unless you give a name; the agent itself is not changed. This is how a standalone agent gets a schedule or a self-loop.
- With no name, in a folder with an unclaimed `brainbase-orchestration.yaml`: claims it, creating the orchestration from the manifest and its member folders and linking this folder. Every member needs a linked agent checkout under `agents/<slug>/`.

Push conflicts: push refuses, and names each conflict, when the cloud holds schedule triggers this checkout has never pulled or that were edited in the cloud since, or when `name`, `description`, `icon`, `icon_color`, or `credit_limit` changed on both sides. `orchestration pull` takes the cloud's side. `--force` takes the file's: it deletes cloud triggers and decisions this folder has never seen and overwrites the cloud-side metadata edits. It covers the graph only; a member's own conflict is settled with `brainbase agent push --force` in that member's folder. A member manifest with a reserved block (`commands`, `hooks`, `files`) refuses the whole run before anything is pushed.

Preconditions (exit 1): `push` and `status` need a folder linked to an orchestration; `pull` needs a link or an id; claiming with `create` needs a manifest and no existing link. A partial `pull` (some members land, others do not) exits 1, names the missing members, and push refuses until they are pulled.

## Cloud record

```bash
brainbase orchestration list --org acme --team <team-id> --json
brainbase orchestration get "Support desk"
brainbase orchestration update -d "Routes inbound support email" --credit-limit 500
brainbase orchestration use "Support desk"
brainbase orchestration delete "Support desk" --yes --json
```

| Command | Arguments and flags | Notes |
| --- | --- | --- |
| `orchestration list` | `--org <id\|slug>`; `--team <id>`; `--all` every team of every organization you are in. | Lists the orchestrations of one team (a lone one is taken; asked at a terminal), with how many members and edges each has. `--json` prints the records as a JSON array. |
| `orchestration get [orchestration]` | `--orchestration`, `-o <id\|name>` (or the argument). | Shows the description, member agents, hand-offs, schedules (marked when off), shared memory, credit limit, and when it last changed. |
| `orchestration update` | `--name <value>`; `--description`, `-d <value>`; `--credit-limit <n>`; `--orchestration`, `-o`. | Changes only the fields you pass and prints the orchestration; pass at least one. |
| `orchestration use [orchestration]` | `--clear` forget the default instead. | Sets the default orchestration for later commands, saved per account in `~/.brainbase/bb.json`. Without an argument it shows a picker (at a terminal). |
| `orchestration delete <orchestration>` | `orchestration`: id or name, required. | Destructive. Permanently deletes the graph; its member agents are kept. Never taken from the folder or the default, so a stray `--yes` cannot pick the target. Asks first; `--yes` skips the question, and without a terminal (or with `--json`) it is required. |

After deleting an orchestration a folder is linked to, delete `.brainbase/orchestration-link.json` before claiming the manifest again with `orchestration create`. Deleting an orchestration while a self-loop tree is running or still stopping returns `enrollment_retained`, naming the root task to stop.

## `agent add|create|list|remove`

Member agents. An agent can belong to one orchestration at a time.

```bash
brainbase orchestration agent list --orchestration "Support desk"
brainbase orchestration agent add Triage --orchestration "Support desk" --dry-run
brainbase orchestration agent create Researcher --from triage
brainbase orchestration agent create Writer --from researcher --self-loop --no-push
brainbase orchestration agent remove "Refund desk" --dry-run
```

| Command | Arguments and flags | Notes |
| --- | --- | --- |
| `orchestration agent list` | `--orchestration`, `-o`. | Each member agent with its id and how many agents it hands off to. A member you cannot open is listed as `(no access)`. |
| `orchestration agent add <agent>` | `agent`: id or name of an agent that already exists. `--dry-run`; `--orchestration`, `-o`. | Adds it as a member. `--dry-run` prints what would change as JSON and changes nothing. |
| `orchestration agent create [name]` | `--from <member>` a member that hands work to the new agent (repeatable); `--to <member>` a member the new agent hands work to (repeatable); `--description`, `-d <value>` what the hand-off is for; `--schema <json>` JSON Schema of what is passed along; `--self-loop` also give it a self-loop; `--harness <id>` (default `claude-code`); `--org <id\|slug>` (default: the orchestration's); `--no-push`. | Runs in an orchestration folder. Creates the agent in the cloud, writes its folder under `agents/`, adds it to `brainbase-orchestration.yaml` with the edges, and pushes the graph. `--no-push` changes the manifest only. |
| `orchestration agent remove <agent>` | `--dry-run`; `--orchestration`, `-o`. | Destructive. Takes the agent's hand-offs and schedule routes out too; the agent itself is kept. Asks first, except with `--dry-run`. |

## `edge list|remove|set`

Hand-offs between member agents.

```bash
brainbase orchestration edge list --orchestration "Support desk"
brainbase orchestration edge set Triage "Refund desk" -d "Refund requests over $50"
brainbase orchestration edge remove Triage "Refund desk"
```

| Command | Arguments and flags | Notes |
| --- | --- | --- |
| `orchestration edge list` | `--orchestration`, `-o`. | Each hand-off as the agent handing off, the agent receiving, and the description of when to hand off. |
| `orchestration edge set <from> <to>` | `--description`, `-d <value>` when to hand off; `--schema <json\|file\|->` JSON Schema of the hand-off payload; `--orchestration`, `-o`. | Adds a hand-off or replaces the one between the same two agents. Leaving out `-d` saves an empty description. An agent to itself is a self-loop: use `orchestration self-loop set`. |
| `orchestration edge remove <from> <to>` | `--orchestration`, `-o`. | Destructive. Both agents stay in the orchestration. |

## `self-loop remove|set`

A self-loop is the edge from an agent to itself; a task on it can start copies of itself to work in parallel. Self-delegation is available only in organizations it is enabled for; the server refuses with `self_edge_disabled` otherwise. Both commands run in an orchestration folder and push the graph.

```bash
brainbase orchestration self-loop set researcher -d "Split the sources"
brainbase orchestration self-loop remove researcher --yes
```

| Command | Arguments and flags | Notes |
| --- | --- | --- |
| `orchestration self-loop set [member]` | `member`: the member's slug (default: the only member). `--description`, `-d <value>` what a copy is for (`""` clears it); `--schema <json>` JSON Schema of what is passed along; `--no-push`. | Adds the self-loop, or edits an existing one. |
| `orchestration self-loop remove [member]` | `--no-push`. | Destructive. Its tasks can no longer start copies of themselves. |

Runtime mode and the limit on children running at once are agent settings: `brainbase agent runtime get|set` (`references/commands-agent.md`). The tree a self-loop produces is read with `brainbase task tree` and `brainbase board …`.

## `schedule list|test|remove|set`

Schedule triggers. Cron is standard 5-field cron, in UTC.

```bash
brainbase orchestration schedule list
brainbase orchestration schedule set "0 9 * * 1-5" --start Triage -m "Go through the overnight queue"
brainbase orchestration schedule set "0 10 * * 1-5" --id 3f2a91c0 --on
brainbase orchestration schedule test 3f2a91c0 --yes
brainbase orchestration schedule remove 3f2a91c0
```

| Command | Arguments and flags | Notes |
| --- | --- | --- |
| `orchestration schedule list` | `--orchestration`, `-o`. | Each schedule's id, cron, whether it is on, the agents it starts, its last run, and its state (or why it is paused). |
| `orchestration schedule set <cron>` | `--id <value>` schedule to change (from `schedule list`); `--start <agent>` agent to start when it fires (repeatable); `--message`, `-m <value>` what the started agent is told; `--off`; `--on`; `--orchestration`, `-o`. | Without `--id` this adds a new schedule. A changed schedule keeps its agents and on/off state unless you supply `--start`, `--on`, or `--off`. |
| `orchestration schedule test <schedule>` | `--orchestration`, `-o`. | Fires the schedule once now: starts real, billable runs on the agents it routes to. Asks first (`--yes` skips), then prints how many agents it started. |
| `orchestration schedule remove <schedule>` | `--orchestration`, `-o`. | Destructive. Asks first. |

## `trigger …`

App and webhook triggers: start agents when something happens. Schedules are under `schedule`.

```bash
brainbase orchestration trigger catalog list --app gmail
brainbase orchestration trigger catalog get gmail-new-email-received
brainbase orchestration trigger add gmail-new-email-received --start Triage --prop labels='["INBOX"]' --test-mode
brainbase orchestration trigger list --json
brainbase orchestration trigger set 3f2a91c0 --on
brainbase orchestration trigger run list 3f2a91c0
brainbase orchestration trigger test 3f2a91c0 --event '{"subject": "Hello"}' --yes
brainbase orchestration trigger fire <node-id> --data '{"ticket": 4512}' --idempotency-key nightly-2026-11-19 --json
brainbase orchestration trigger remove 3f2a91c0
```

| Command | Arguments and flags | Notes |
| --- | --- | --- |
| `trigger catalog list [query]` | `--app <slug>` only this app. | Searches the catalog of app triggers by words, by app, or both; shows up to 30 matches. |
| `trigger catalog get <key>` | none | Shows the app, the description, and each prop with its type, marking the required ones. |
| `trigger add <key>` | `--start <agent>` agent each event starts (repeatable); `--message`, `-m <value>`; `--prop <name=value>` (repeatable); `--account <id>` which connected account, when there are several; `--off` add it switched off; `--test-mode` events are recorded and start nothing; `--open` open the connect link in a browser (default at a terminal; `--no-open` to not); `--orchestration`, `-o`. | Deploys an app trigger on the orchestration's account for that app. With no account yet, it prints a link that connects one, opens it, waits, then adds the trigger. It is live unless you supply `--off` or `--test-mode`. |
| `trigger list` | `--orchestration`, `-o`. | App triggers (the app event, its state, the agents it starts, how many times it fired) and webhook triggers (whether its URL is public, whether it is on, the agents it starts). Each `--json` row has `kind`: `app` or `webhook`. |
| `trigger set <trigger>` | `--on`; `--off`; `--test-mode`; `--orchestration`, `-o`. | Switches an app trigger. Pass exactly one of the three; it does not ask first. Name the trigger by id, 4 or more leading characters of it, or its trigger key. |
| `trigger run list <trigger>` | `--orchestration`, `-o`. | What an app trigger fired, newest first: the last 20 events, when each arrived, the mode it ran in, how many agents it started, and any error starting them. |
| `trigger test <trigger>` | `--event <json\|file\|->`; `--orchestration`, `-o`. | Fires an app trigger once now: real, billable runs. Uses the latest event the trigger received, or `--event`. Works whether the trigger is on or off. Asks first. |
| `trigger fire <trigger>` | `trigger`: a webhook trigger's `node_id` from `brainbase-orchestration.yaml`, or its trigger id. `--data`, `-d <json>` the payload (default `{}`); `--idempotency-key <key>`; `--orchestration`, `-o`. | Fires a webhook trigger with your credentials, whether or not its public URL is on: real, billable runs. A retry with the same key fires once. A fire that is recorded but starts nothing, or fails partway, exits 1 and says how many started. |
| `trigger remove <trigger>` | `--orchestration`, `-o`. | Destructive. Removes an app trigger; later events in the app start nothing. |

## `decision get|set`

Decision nodes, as JSON.

```bash
brainbase orchestration decision get > d.json && $EDITOR d.json && brainbase orchestration decision set -f d.json
```

| Command | Flags | Notes |
| --- | --- | --- |
| `orchestration decision get` | `--orchestration`, `-o`. | Prints the decision nodes in the shape `decision set` takes. |
| `orchestration decision set` | `--file`, `-f <file\|->` required (JSON file, or `-` for stdin); `--orchestration`, `-o`. | Destructive: replaces the decision nodes, and a decision left out is deleted, so it asks first. |

The sources do not document the JSON shape beyond "what `decision get` prints"; read it with `get` rather than writing one from scratch.

## `secret list|unset|set`

Secrets shared by members: member agents inherit every secret listed. Values are never shown.

```bash
brainbase orchestration secret list --orchestration "Support desk"
brainbase orchestration secret set STRIPE_API_KEY                      # hidden prompt at a terminal
brainbase orchestration secret set STRIPE_API_KEY --value-stdin < stripe-key.txt
brainbase orchestration secret unset STRIPE_API_KEY
```

| Command | Arguments and flags | Notes |
| --- | --- | --- |
| `orchestration secret list` | `--orchestration`, `-o`. | Names only. |
| `orchestration secret set <name>` | `--value-stdin`; `--orchestration`, `-o`. | The name must be `UPPER_SNAKE_CASE`; setting a name again replaces its value. At a terminal it asks for the value without showing it; otherwise pipe it in with `--value-stdin` (one trailing newline is dropped). There is no flag that takes the value, so it never lands in argv. |
| `orchestration secret unset <name>` | `--orchestration`, `-o`. | Destructive. Member agents stop inheriting it. |

## `mcp add|list|remove`

MCP servers shared by members.

```bash
brainbase orchestration mcp add linear --url https://mcp.linear.app/mcp --oauth
brainbase orchestration mcp add fetch --command uvx --arg mcp-server-fetch
brainbase orchestration mcp list --json
brainbase orchestration mcp remove linear --yes
```

| Command | Arguments and flags | Notes |
| --- | --- | --- |
| `orchestration mcp add <name>` | `--url <value>` remote server URL; `--command <value>` local command (stdio servers); `--arg <value>` argument for `--command` (repeatable); `--oauth` the server needs a sign-in; `--orchestration`, `-o`. | Prints its connection state once added. With `--oauth`, finish the sign-in in the web app: an inherited server cannot be authorized with `brainbase agent mcp connect`. |
| `orchestration mcp list` | `--orchestration`, `-o`. | Each server with whether it is on, its connection state, and its URL or command. URLs are printed without their query string and commands without their arguments, `--json` included; env and header values are never returned. |
| `orchestration mcp remove <name>` | `--orchestration`, `-o`. | Destructive. Member agents no longer get it from the orchestration. |

## `memory status|enable|disable`

The shared memory switch. Each takes `--orchestration`, `-o`.

| Command | Notes |
| --- | --- |
| `orchestration memory status` | Shows whether the member agents have the shared memory tools. |
| `orchestration memory enable` | Gives the member agents the shared memory tools. Does not ask first. |
| `orchestration memory disable` | Destructive. Takes the shared memory tools away from the member agents. Asks first. |

## Old names

None of these is a command or an alias in 0.70.5, although the docs' prose pages still use some of them.

| Old | Current |
| --- | --- |
| `orch …` | `orchestration …` |
| `orchestration add-agent <name>`, `orch add <name>` | `orchestration agent create [name]` (new agent), or `orchestration agent add <agent>` (existing agent) |
| `orchestration self-loop <member> [--remove]` | `orchestration self-loop set [member]`, `orchestration self-loop remove [member]` |
| `orchestration from-agent` | `orchestration create --from-agent <id>` |
