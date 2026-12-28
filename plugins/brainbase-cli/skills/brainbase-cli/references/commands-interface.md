Source: brainbase --help --json, @brainbase-labs/cli 0.70.5
Source: https://docs.brainbaselabs.com/cli/commands/interface; https://docs.brainbaselabs.com/cli/reference/exit-codes
Snapshot: 2026-12-01

# `brainbase interface`

## Contents

- Overview and naming an interface
- What spends credits and what is destructive
- `interface list|get|open`
- `interface create|rename`
- `interface access|threads`
- `interface build`, `interface build list`, `interface rebuild`
- `interface upload`
- `interface preview`
- `interface publish`, `interface rollback`, `interface release list`, `interface version list`
- `interface address set`, `interface archive|unarchive`
- Old names

## Overview and naming an interface

An interface is a dashboard for an agent: build it in a conversation, publish it, and choose who can open it. What interfaces are, which harnesses can build one, and the console flow: `brainbase-interfaces`.

`<interface>` is an interface id (`intf_…`), its address, or its name. On every command except `create`, `--agent`, `-a <id|name>` narrows the lookup to interfaces of that agent. On `create` it names the agent the interface is created on (default: `BB_AGENT`, the linked folder, `brainbase agent use`, else a picker).

Every command takes the global flags `--json`, `--yes` (`-y`), `--help` (`-h`), and `--no-color`.

## What spends credits and what is destructive

- `interface build` opens a build conversation, which is a task on the interface's agent, so it spends credits like any task. `interface preview` serves from that conversation's sandbox.
- Marked destructive by the CLI (each asks before changing anything; `--yes` skips the question and is needed without a terminal or with `--json`): `access`, `threads`, `address set`, `archive`, `unarchive`, `rollback`, and `upload`.
- `publish` is not marked destructive but changes what viewers see: it shows what is live and what replaces it, then asks first.
- `rename` and `rebuild` do not ask.

## `interface list|get|open`

```bash
brainbase interface list --agent "Refund desk" --archived
brainbase interface get sales-dashboard --json
brainbase interface open sales-dashboard
```

| Command | Flags | Notes |
| --- | --- | --- |
| `interface list` | `--agent`, `-a`; `--archived` include archived interfaces; `--only-archived`. | Each interface you can see with its id, name, address, state (`live`, `building`, `draft`, or `archived`), who can open it, and when it was last edited. Archived ones are hidden by default. |
| `interface get <interface>` | `--agent`, `-a`. | Its id, agent, state, live address, who can open it, whether viewers see every conversation, the live release, the draft version, and any build conversation running on it. |
| `interface open <interface>` | `--agent`, `-a`. | Prints the URL viewers open. With nothing published yet it fails with `not_published` (exit 4) and says how to publish. `--json`: `{"id", "url"}`. |

## `interface create|rename`

```bash
brainbase interface create --agent "Refund desk" --name "Sales dashboard" --everyone
brainbase interface create --name "Ops board" --people me,ana@example.com --address ops-board --json
brainbase interface rename sales-dashboard "Sales board"
```

| Command | Arguments and flags | Notes |
| --- | --- | --- |
| `interface create` | `--name <value>` required; `--address <slug>` lowercase letters, digits, and hyphens; `--everyone` everyone in the organisation can open it; `--people <emails\|ids\|me>` only these people (comma-separated); `--idempotency-key <key>`; `--agent`, `-a`. | Nothing is live until a build is published, and nobody can open it until you choose who can. Emails are checked against the agent's organisation before anything is created. If the answer is lost, run it again with the `--idempotency-key` it prints; a replay leaves an audience someone has set since alone. |
| `interface rename <interface> <name>` | `--agent`, `-a`. | A name with spaces is one quoted argument. Does not ask, since viewers keep the same address. |

## `interface access|threads`

```bash
brainbase interface access sales-dashboard
brainbase interface access sales-dashboard --add ana@example.com --yes
brainbase interface threads sales-dashboard --private --yes
```

| Command | Flags | Notes |
| --- | --- | --- |
| `interface access <interface>` | `--everyone`; `--people <emails\|ids\|me>` replaces the list; `--add <emails\|ids\|me>`; `--remove <emails\|ids\|me>`; `--agent`, `-a`. | With no flag, prints who can open it and whether viewers see every conversation. Pass one of the four to change it. People are emails (see `brainbase member list`), user ids, or `me` under a signed-in session. A change asks first and re-reads the saved list after you agree, so someone added in between is kept. |
| `interface threads <interface>` | `--shared` viewers see every conversation on the agent except build conversations; `--private` each viewer sees only their own; `--agent`, `-a`. | With no flag, prints the setting. A change asks first. |

## `interface build`, `interface build list`, `interface rebuild`

```bash
brainbase interface build sales-dashboard "Add a weekly revenue chart"
brainbase interface build list sales-dashboard --json
brainbase interface rebuild sales-dashboard --version <version-id> --no-wait --json
```

| Command | Arguments and flags | Notes |
| --- | --- | --- |
| `interface build <interface> <request>` | `request`: what to build or change. `--timeout <seconds>` (default 900); `--idempotency-key <key>`; `--agent`, `-a`. | Opens a build conversation on the interface's agent with your request, streams it like `brainbase task logs --follow`, then waits for the build of the version it committed. Refuses while another build conversation holds the interface. When the agent needs more from you it prints its question and how to reply (`brainbase task send`). Under `--json` it prints NDJSON: the events, then one `{"type":"result"}` line with `task_id`, `version_id`, `build_id`, and `status`. |
| `interface build list <interface>` | `--agent`, `-a`. | The interface's builds, newest first, with status, source version, and any error. Publish one with `brainbase interface publish --build`. |
| `interface rebuild <interface>` | `--version <version id>` the source version to build (default: the draft); `--wait` (default; `--no-wait` returns the operation at once); `--timeout <seconds>` (default 900); `--idempotency-key <key>`; `--agent`, `-a`. | Requests a build of the draft version, or of `--version`, and waits for it. A build of the same version already running is waited on instead of refused. A build changes nothing viewers see, so nothing is asked. |

## `interface upload`

```bash
brainbase interface upload sales-dashboard ./dashboard --publish
brainbase interface upload <interface-id> -m "New chart" --json
```

`brainbase interface upload <interface> [dir]` sends a local project folder (default: the current one) to the interface as one commit and one source version. Marked destructive.

| Flag | Description |
| --- | --- |
| `--message`, `-m <value>` | What changed, for the version history. |
| `--keep` | Do not delete files the folder does not have. |
| `--publish` | Build the new version and put it live, as `interface rebuild` and `interface publish` do. |
| `--timeout <seconds>` | How long to wait (default 900). |
| `--agent`, `-a` | Only interfaces of this agent. |

Only changed files are sent, and files the interface has that the folder does not are deleted after asking (keep them with `--keep`). Inside a Git checkout, `.gitignore` is respected; `.git`, `node_modules`, `.next`, `.vercel`, and `.env` files are never sent. Limits: at most 1000 files, 4 MiB a file, and 16 MiB in all.

## `interface preview`

```bash
brainbase interface preview sales-dashboard
brainbase interface preview <interface-id> --task <task-id> --json
```

Serves the unpublished draft from a build conversation's sandbox and prints the preview address, which opens for people who can edit the agent. Nothing is published.

| Flag | Description |
| --- | --- |
| `--task <task id>` | The build conversation to preview (default: the one running now, else the most recent). |
| `--wait` | Wait for the dev server (default); `--no-wait` returns the operation at once. |
| `--timeout <seconds>` | How long to wait (default 300). Still starting at the deadline exits 1. |
| `--agent`, `-a` | Only interfaces of this agent. |

## `interface publish`, `interface rollback`, release and version history

```bash
brainbase interface publish sales-dashboard
brainbase interface publish <interface-id> --build <build-id> --yes --json
brainbase interface release list sales-dashboard
brainbase interface rollback sales-dashboard --release <release-id> --yes
brainbase interface version list sales-dashboard --json
```

| Command | Flags | Notes |
| --- | --- | --- |
| `interface publish <interface>` | `--build <build id>` (default: the newest succeeded one); `--wait` (default; `--no-wait` returns the operation at once); `--timeout <seconds>` (default 300); `--idempotency-key <key>`; `--agent`, `-a`. | Makes a build live. Without `--build` it picks the newest build that succeeded, but refuses one that was rolled back or is of a version older than the live one, and asks for `--build` instead. Shows what is live and what replaces it, then asks first. A build already live is not an error. |
| `interface rollback <interface>` | `--release <release id>` required; `--idempotency-key <key>`; `--agent`, `-a`. | Destructive. Republishes an earlier release; it goes live under a new release id. Shows what is live and what replaces it, then asks first. Rolling back to the release already live is not an error. |
| `interface release list <interface>` | `--agent`, `-a`. | Published releases, newest first, with the live one marked. |
| `interface version list <interface>` | `--agent`, `-a`. | Saved source versions, newest first, with the commit and summary. Rebuild one with `brainbase interface rebuild --version`. |

Ctrl-C during `build`, `rebuild`, `publish`, or `preview` exits 130 and stops only the wait: the build, publish, or preview carries on at the server.

## `interface address set`, `interface archive|unarchive`

```bash
brainbase interface address set sales-dashboard sales-board
brainbase interface archive sales-dashboard --yes --json
brainbase interface unarchive sales-dashboard
```

| Command | Notes |
| --- | --- |
| `interface address set <interface> <address>` | Destructive. Moves the interface to a new address (the first part of its URL): lowercase letters, digits, and hyphens. The address is checked first, so a taken address or one that breaks the rules changes nothing. Asks before moving: viewers sign in again at the new address, and the old one keeps redirecting to it. |
| `interface archive <interface>` | Destructive. Hides it and stops its address working. Archiving one that is already archived changes nothing and succeeds. |
| `interface unarchive <interface>` | Marked destructive. Everyone who could open it before it was archived can open it again. Unarchiving one that is not archived changes nothing and succeeds. |

All three take `--agent`, `-a`.

## Old names

None of these is a command or an alias in 0.70.5.

| Old | Current |
| --- | --- |
| `interface ls` | `interface list` |
| `interface versions <id>` | `interface version list <interface>` |
| `interface builds <id>` | `interface build list <interface>` |
| `interface releases <id>` | `interface release list <interface>` |
| `interface address <id> <slug>` | `interface address set <interface> <address>` |
