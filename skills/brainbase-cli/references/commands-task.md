Source: brainbase --help --json, @brainbase-labs/cli 0.70.5
Source: https://docs.brainbaselabs.com/cli/commands/task; https://docs.brainbaselabs.com/cli/scripting; https://docs.brainbaselabs.com/cli/reference/exit-codes
Source: https://docs.brainbaselabs.com/cli/concepts/agents (self-loop trees and `task stop --tree`); https://docs.brainbaselabs.com/docs/models (`task update --model` refusals)
Snapshot: 2026-12-01

# `brainbase task`

## Contents

- Overview, targeting, and credentials
- `task create`
- `task list`
- `task get`
- `task logs` (and `--follow`)
- `task send`
- `task stop`
- `task tree`
- `task update`
- `task delete`
- `task files list|cat|download|upload|delete`
- Dispatch and assert in CI
- Exit codes and JSON errors

## Overview, targeting, and credentials

`brainbase task <command>` (or `bb task <command>`): `create`, `list`, `get`, `logs`, `send`, `stop`, `tree`, `update`, `delete`, and the `files` sub-group. Every command takes the global flags `--json`, `--yes` (`-y`), `--help` (`-h`), and `--no-color`.

Spends credits: `task create` and `task send` start agent turns (the run, its sandbox, and any evaluation judges). Destructive (marked so by the CLI): `task delete` and `task files delete`.

| Thing | Rule |
| --- | --- |
| `<task>` argument | The task id, or 6 or more leading characters of a recent one. |
| `--agent`, `-a <id\|name>` on `create` | The agent to run on. Default: `BB_AGENT`, then the linked folder (`brainbase.agent.yaml`), then the default agent (`brainbase agent use`), then a picker. |
| `--agent`, `-a <id\|name>` on `list` | Only this agent's tasks (default: `BB_AGENT`). |
| `--agent`, `-a <id\|name>` elsewhere | Look a short task id up among this agent's tasks. |

Credentials follow the usual order (`BRAINBASE_TOKEN`, then the login session, then the saved token). In CI export `BRAINBASE_TOKEN`; changing a task needs the `publish` scope on a PAT.

## `task create`

Start a task. `brainbase task create [message...] [flags]`

```bash
brainbase task create "Summarise yesterday's refunds" --wait
brainbase task create -a Researcher -f data.csv "Analyse this file" --follow
brainbase task create --message-file brief.md --title "Review"
brainbase task create "Investigate the alert" --metadata ticket=4821 --json
```

The message is the arguments, `--message`, or `--message-file` (a file, or `-` for stdin); at a terminal it is asked for when none is given. With `--interface`, the task runs on the interface's own agent.

| Flag | Description |
| --- | --- |
| `--agent`, `-a <id\|name>` | The agent (see targeting above). |
| `--message <text>` | The first message, instead of the arguments. |
| `--message-file <file\|->` | Read the first message from a file, or `-` for stdin. |
| `--title <text>` | Task title (default: named automatically). |
| `--file`, `-f <path>` | Attach a local file to the first message. Repeatable, 25 MB each. Files are uploaded to the workspace under `uploads/` and named in the first message. |
| `--model <id>` | Model for this task (ids: `brainbase model list`). |
| `--version <v>` | Run a saved version of the agent: `12`, `v12`, or a version id. |
| `--interface <id>` | Open it as a build conversation for this interface (on the interface's agent). |
| `--metadata <key=value>` | Label the task. Repeatable. |
| `--wait`, `-w` | Block until the task finishes; exit 1 unless it succeeded. |
| `--timeout <secs>` | With `--wait`: give up after this many seconds and exit 1. |
| `--follow` | Print the transcript live until the task settles (Ctrl-C detaches). |

Without `--wait` or `--follow` the command returns once the first run is accepted. `--json` prints `task_id`, `agent_id`, and `status`; with `--wait`, also `outcome` and `exit_code`; with `--follow`, then one event per line.

`--wait` passes only on a task that succeeded. A task that ends needing more information from you, a failed task, and a timeout all exit 1, so none of them reads as a pass. Ctrl-C exits 130 and the task keeps running; stop it with `task stop`.

## `task list`

List recent tasks you can reach, newest first. `brainbase task list [flags]`

```bash
brainbase task list -a "Refund desk" --status fail
brainbase task list --metadata ticket=4821 --limit 20 --json
```

| Flag | Description |
| --- | --- |
| `--agent`, `-a <id\|name>` | Only this agent's tasks (default: `BB_AGENT`). |
| `--interface <id>` | Only this interface's build conversations (a plain list hides build conversations). |
| `--metadata <key=value>` | Only tasks carrying this label. Repeatable; all must match. |
| `--status <value>` | Only tasks in this status (`running`, `idle`, `success`, `fail`, …), filtered from the page the server returns. |
| `--limit <n>` | At most this many (1-200, server default 50). |

`--json` prints the tasks as an array. `task ls` is not listed as a command or an alias in 0.70.5; use `task list`.

## `task get`

Show a task: status, agent, model, sandbox, and evaluation verdicts. `brainbase task get <task> [flags]`

```bash
brainbase task get 3f2a91c0
brainbase task get 3f2a91c0 -a "Refund desk" --json
```

`--json` prints `{"task": …, "eval_runs": […]}`. Flag: `--agent`, `-a`.

## `task logs`

Print a task's transcript, one line per event. `brainbase task logs <task> [flags]`

```bash
brainbase task logs 3f2a91c0
brainbase task logs 3f2a91c0 --follow
brainbase task logs 3f2a91c0 -f --json > events.ndjson
```

| Flag | Description |
| --- | --- |
| `--agent`, `-a <id\|name>` | Look a short task id up among this agent's tasks. |
| `--follow`, `-f` | Stay attached and print events as they land (Ctrl-C detaches). |
| `--limit <n>` | Stop after this many events; with `--follow`, the first page size. |

`--follow` resumes where it left off after a dropped connection and stays attached until the task finishes and any queued follow-ups have run. `--json` prints `{"items": […]}`; with `--follow`, one event per line (NDJSON).

Exit codes with `--follow`:

| Code | Meaning |
| --- | --- |
| `0` | The task reached a terminal state. This says the follow finished, not that the task passed; use `task create --wait` when a job must fail on a failed task. |
| `1` | The stream was refused, or unreachable for 60 seconds. |
| `130` | Ctrl-C. The task keeps running. |
| `143` | Stopped by SIGTERM (the exit-codes page; a CI step's timeout, for example). |

## `task send`

Send a follow-up message. `brainbase task send <task> [message...] [flags]`

```bash
brainbase task send 3f2a91c0 Also check last week --follow
brainbase task send 3f2a91c0 --message-file notes.md -f refunds.csv
```

The message is sent even while the agent is running: it is queued behind the running turn. This is also how you answer an agent that stopped to ask a question, including a build conversation started by `brainbase interface build`. The message is the arguments or `--message-file`; at a terminal it is asked for when omitted.

| Flag | Description |
| --- | --- |
| `--agent`, `-a <id\|name>` | Look a short task id up among this agent's tasks. |
| `--message-file <file\|->` | Read the message from a file, or `-` for stdin. |
| `--file`, `-f <path>` | Attach a local file. Repeatable, 25 MB each; uploaded to the workspace under `uploads/` first. |
| `--input-id <uuid>` | Recover an earlier send: its id, with the identical message. |
| `--generation <n>` | Retry with the generation an earlier send printed. |
| `--follow` | Then print the transcript live until the task settles. |

Exits 1 when the follow-up is unconfirmed, cancelled, or failed. To retry the same request safely, pass the `--input-id` (and `--generation`) it printed; `--json` errors carry them as details.

## `task stop`

Stop a task. `brainbase task stop <task> [flags]`

```bash
brainbase task stop 3f2a91c0
brainbase task stop 3f2a91c0 --tree --reason "Runaway loop"
```

Stops execution and cancels pending follow-ups, keeping their text; the task is kept and takes new messages. Stopping a task inside a self-loop tree stops everything below it; `--tree` is the explicit form and prints how many tasks were covered (a task outside a tree is refused with `--tree`). The command prints the generation to retry with if the stop is interrupted.

| Flag | Description |
| --- | --- |
| `--agent`, `-a <id\|name>` | Look a short task id up among this agent's tasks. |
| `--tree` | Stop the task and every task below it, and print the receipt. |
| `--reason <text>` | With `--tree`: recorded with the stop (500 characters max). |
| `--generation <n>` | Retry with the generation an earlier stop printed. |

Ctrl-C on `task create --wait` or `task logs --follow` only detaches; `task stop` is how you cancel remote work. A self-loop tree that is still running blocks deleting its tasks, agent, or orchestration with `enrollment_retained`; stop the root with `brainbase task stop <root> --tree`, then delete.

## `task tree`

Show a self-loop task and the copies it spawned. `brainbase task tree <task> [flags]`

```bash
brainbase task tree 3f2a91c0
brainbase task tree 3f2a91c0 --depth 1 --json
```

Prints the depth, status, and capacity of each task below this one, and whether it is waiting on children (its own turn is over while tasks below it are still running or queued).

| Flag | Description |
| --- | --- |
| `--agent`, `-a <id\|name>` | Look a short task id up among this agent's tasks. |
| `--depth <n>` | Levels below the task to read (default: all; `0` for the summary alone). |
| `--max-tasks <n>` | Stop reading after this many tasks (default 500, at most 10000). |

The tree's shared message board is `brainbase board …` (`references/commands-other.md`). Self-loops are set up with `brainbase orchestration self-loop set` (`references/commands-orchestration.md`).

## `task update`

Rename a task, change its labels, or change its model. `brainbase task update <task> [flags]`

```bash
brainbase task update 3f2a91c0 --title "Refund audit"
brainbase task update 3f2a91c0 --metadata stage=review --clear-model --json
```

Changes only what you pass, including while the task runs.

| Flag | Description |
| --- | --- |
| `--agent`, `-a <id\|name>` | Look a short task id up among this agent's tasks. |
| `--title <text>` | New title. |
| `--clear-title` | Remove the title; automatic titling may name it again. |
| `--metadata <key=value>` | Set one label, keeping the others. Repeatable. |
| `--unset-metadata <key>` | Remove one label. Repeatable. |
| `--clear-metadata` | Remove every label. With `--metadata`, the labels become exactly those given. |
| `--model <id>` | Model for later turns (applies from the next turn). |
| `--clear-model` | Go back to the agent's default model. |

Label edits apply in one step on the server, so concurrent edits are kept. The server decides whether a model fits the task's harness and refuses with its own reason; which models run on which harness is in `brainbase-llm-gateway`.

## `task delete`

Delete a task. Destructive. `brainbase task delete <task> [flags]`

```bash
brainbase task delete 3f2a91c0
brainbase task delete 3f2a91c0 --yes --json
```

Permanently deletes a stopped task and its transcript and tears down its sandbox. A running task is refused (exit 5) before anything is asked: deleting never stops one, so run `brainbase task stop` first. Then it asks; `--yes` skips the question and is needed with `--json` or without a terminal. `--json` prints `id`, `kind`, `name`, and `deleted`. Flag: `--agent`, `-a`.

## `task files`

A task's workspace files. All five take `--agent`, `-a <id|name>` to look a short task id up among one agent's tasks.

| Command | What it does | Flags and notes |
| --- | --- | --- |
| `task files list <task> [path]` | List files in the workspace, folders first, each with its size and when it changed. | Without a path it lists the workspace root. |
| `task files cat <task> <path>` | Print a file to standard output exactly as stored. | Binary files can be piped or redirected; `--json` does not change the output. |
| `task files download <task> <path>` | Save a file under its own name in the current folder. | `--out`, `-O <path>` where to save it. A local file of that name is overwritten. |
| `task files upload <task> <files...>` | Upload local files into the workspace root, each keeping its name. | `--to <folder>` a folder in the workspace. Every local file is checked before the first upload, so a missing one uploads nothing. |
| `task files delete <task> <path>` | Delete a file or folder from the workspace. Destructive. | `--recursive`, `-r` for a folder and everything in it. Asks first; `--yes` skips the question. |

```bash
brainbase task files list 3f2a91c0 reports --json
brainbase task files cat 3f2a91c0 out/chart.png > chart.png
brainbase task files download 3f2a91c0 out/refunds.csv --out ~/Downloads/refunds.csv
brainbase task files upload 3f2a91c0 data.csv notes.md --to inputs
brainbase task files delete 3f2a91c0 tmp --recursive --yes
```

An agent's shared folder (not one task's workspace) is `brainbase agent filesystem …` in `references/commands-agent.md`.

## Dispatch and assert in CI

```bash
#!/usr/bin/env bash
set -euo pipefail

# Export a PAT held in the CI secret store; never write its value into the script.
export BRAINBASE_TOKEN="$BRAINBASE_PAT"

status=0
result=$(brainbase task create \
  --agent "$AGENT_ID" \
  --message "run the release checklist for $GIT_SHA" \
  --wait --timeout 1800 --json) || status=$?

[ "$status" -eq 0 ] && exit 0

# `create` can fail before a task exists (expired PAT, unreachable control
# plane), so there may be no id to read.
task_id=$(jq -r '.task_id // empty' <<<"$result" 2>/dev/null || true)

if [ -n "$task_id" ]; then
  echo "Task $task_id did not pass:"
  brainbase task logs "$task_id" || true
else
  echo "Could not start the task: $result"
fi

exit "$status"
```

## Exit codes and JSON errors

Task commands use the CLI's general codes: `0` worked, `1` could not be done (including a task that did not succeed under `--wait`), `2` wrong usage or a question that needs `--yes` without a terminal, `3` not signed in or not allowed, `4` not found, `5` conflict (a running task on `task delete`), `130` cancelled. Full table: `references/exit-codes.md`.

With `--json`, errors go to stderr as `{"error": …}`; the scripting page gives the usual shape as `{"error": {"code", "message", "hint"}}`. Test the exit code before parsing.
