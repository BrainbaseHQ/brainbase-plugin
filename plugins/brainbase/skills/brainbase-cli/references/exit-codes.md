Source: brainbase --help --json, @brainbase-labs/cli 0.70.5 (exit-code table and per-command notes)
Source: https://docs.brainbaselabs.com/cli/reference/exit-codes; https://docs.brainbaselabs.com/cli/scripting
Snapshot: 2026-12-01

# Exit codes

## Contents

- The general table
- `brainbase run` passes its command's code through
- Interrupting a wait exits 130
- "Nothing to do" still exits 0
- Preconditions the command cannot meet
- Partial outcomes
- With `--json`
- Per-command notes

Test zero against non-zero first; the code then says what kind of failure it was. With `--json`, the error's `code` says more.

## The general table

| Code | Name | Meaning |
| --- | --- | --- |
| `0` | `ok` | The command did what you asked, or there was nothing to do. |
| `1` | `failed` | It could not be done: the server refused, a task or build failed, or something else went wrong. The reason is printed on stderr. |
| `2` | `usage` | The command was used wrongly: a missing or unknown argument or flag, input the server rejected as invalid, a name that matches more than one thing, or a question that needs `--yes` (or a flag) without a terminal. |
| `3` | `auth` | Not signed in, or not allowed to do this. Run `brainbase login`, or check the token in `BRAINBASE_TOKEN`. |
| `4` | `notFound` | What you named does not exist, or you cannot see it. |
| `5` | `conflict` | Someone changed it at the same time, or it already exists; read it again and retry. |
| `130` | `cancelled` | You cancelled it: Ctrl-C, Esc, or no at a prompt (128 + SIGINT). |
| `143` | — | `task logs --follow` stopped by SIGTERM (128 + SIGTERM). Listed on the docs page, not in the CLI's own table. |
| your command's own code, `2`, or `127` | — | Only from `brainbase run`, which reports your command's outcome. |

The commands that keep their older output for existing automation (`mcp check`, `agent pull`, `agent push`, `link`, and `sync`) exit `1` for any failure, so do not expect `2`–`5` from them.

The earlier snapshot of this skill said `1` was the only failure code and that `2` came only from `brainbase run`. That is no longer true: scripts that test `== 1` should test for non-zero instead.

```bash
brainbase agent push --yes || exit 1

if ! brainbase skill publish --name acme/thing --skill-version 1.2.0 --yes; then
  echo "publish failed" >&2
  exit 1
fi
```

## `brainbase run` passes its command's code through

`brainbase run <command>` runs your command with `.brainbase/secrets.env` loaded and returns the command's code. If the command dies on a signal, `brainbase run` re-raises it so your shell sees the real cause.

| Code | Meaning |
| --- | --- |
| `2` | No command was given (usage error, on stderr). |
| `127` | The command was not found on `PATH`. |
| `1` | The command could not be started for another reason. |
| anything else | Whatever your command exited with, forwarded unchanged. |

Under `brainbase run`, test for non-zero rather than for `1`, and read `2` and `127` as the CLI's own failures.

## Interrupting a wait exits 130

Commands that wait on something happening elsewhere exit `130` on Ctrl-C. Stopping the wait never cancels the work. The docs page writes some of these with earlier command names; the left column gives the 0.70.5 name.

| Command | What keeps going |
| --- | --- |
| `login` | Nothing; no session is saved. |
| `task create --wait` | The task. Stop it with `task stop`. |
| `task logs --follow` | The task. SIGTERM exits `143` instead. |
| `agent version list --wait` | Saving the version. |
| `interface build`, `rebuild`, `publish`, `preview` | The build, publish, or preview on the server. |
| `agent mcp connect` (docs: `mcp connect`) | The link, until it expires. |
| `agent app connect` (docs: `integrations connect`) | The link, until it expires. |
| `agent connect github` / `linear`, `agent surface github|linear wait`, `agent surface linear reconnect` | The setup in the browser. |
| `agent surface slack wait` | The link; finishing in the browser still connects Slack. |
| `benchmark run --watch`, `benchmark run watch` | The benchmark run. |
| `board post list --follow` | Nothing to cancel; it only reads. |

Declining at a prompt is also `130` in the CLI's table ("no at a prompt"). The docs page's prose still says declining a confirmation is "nothing to do"; when a script must tell the two apart, supply `--yes` or do not run the command.

## "Nothing to do" still exits 0

`agent push` with no local changes prints `Nothing to push — local is in sync with the cloud.` and exits 0; `sync` with nothing new does the same. `template remove` and `skill remove` on something not installed print that they found no installation and exit 0, so a teardown script can remove unconditionally. `interface archive` on an archived interface, `interface unarchive` on one that is not archived, and `interface publish` of a build already live also succeed.

Exception: `skill update <slug>` on a missing skill prints the same sentence as `skill remove`, `No skill named <slug> found.`, but exits 1 (updating an absent skill leaves it missing). Branch on the exit code, not the text.

## Preconditions the command cannot meet

"This folder is not linked to any agent", "no `brainbase.agent.yaml` here", and similar print as warnings but exit 1; scripts should treat them as failures. The remove verbs are the exception above.

| Command | Precondition |
| --- | --- |
| `agent push`, `agent unpack` | A `brainbase.agent.yaml` that exists and carries an `id`. |
| `agent status`, `sync` | The folder is linked to an agent. |
| `agent create` (claiming) | The folder does not already belong to an agent. |
| `orchestration push`, `orchestration status`, `orchestration agent create` (docs: `orchestration add-agent`) | The folder is linked to an orchestration. |
| `orchestration pull` | A link, or an orchestration id as an argument. |
| `orchestration create` (claiming) | A `brainbase-orchestration.yaml`, and no existing link. |
| `skill update` | A skill installed under that name. |

## Partial outcomes

A partial result exits 1, but the output names what landed and the command to run next; the work that succeeded is kept, not rolled back.

| Command | Partial outcome | What you see |
| --- | --- | --- |
| `template publish` | The template publishes but a skill inside it stays inline. | The inline skills are named; the run closes on `PUBLISHED (PARTIAL)`. |
| `orchestration pull` | Some members materialise and others do not. | How many of how many landed, the missing members, and a note that `orchestration push` will refuse until they are pulled. |
| `agent create` | The agent is created and linked but local content does not upload. | `CREATED (NO CONTENT)`, with the retry command, which is `brainbase agent push`. |
| `orchestration trigger fire` | The fire is recorded but starts nothing, or fails partway. | Exit 1, and how many agents started. |

`team list` reports a partial read at exit 0: organizations it could not read carry an `error` field in `--json` with the reason on stderr; check that field, not the exit code.

## With `--json`

`--json` changes the shape of output, not the outcome. stdout stays valid JSON or empty on failure, and `--json` never turns a failure into a success. `agent status` exits 1 when it cannot reach the control plane, so an unreachable control plane never reads as "in sync".

Where the reason lands is not uniform. Most commands print `{"error": {"code", "message", "hint"}}` on stderr. Others exit non-zero and still print their normal payload, leaving a field in it to carry the answer (`agent status --json` on an unlinked folder, `whoami --json` with no credential). Read the exit code first, the payload second.

```bash
if ! out=$(brainbase agent list --json); then
  echo "agent list failed" >&2
  exit 1
fi
echo "$out" | jq 'length'     # agent list --json is a bare array
```

`brainbase mcp check` reports unreachable servers in its payload and still exits 0; read `check_status` and the per-server entries. In CI, `CI` or `BRAINBASE_NON_INTERACTIVE=1` makes a command that would ask refuse (exit `2`) unless `--yes` is given.

## Per-command notes

Stated by the CLI's own command descriptions in 0.70.5.

| Command | Code and condition |
| --- | --- |
| `task create --wait` | `0` only when the task succeeded; `1` otherwise, including when `--timeout` elapses; `130` on Ctrl-C (the task keeps running). |
| `task logs --follow` | `0` when the task reached a terminal state (even a failed one); `1` when the stream was refused or unreachable for 60 s; `130` on Ctrl-C. |
| `task send` | `1` when the follow-up is unconfirmed, cancelled, or failed. |
| `task delete` | `5` when the task is still running (stop it first). |
| `board post list --follow` | `130` on Ctrl-C; `1` when the Board refuses the read. |
| `interface open` | `4` (`not_published`) when nothing is published yet. |
| `interface preview` | `1` when the dev server is still starting at the deadline. |
| `benchmark run watch`, `benchmark run --watch` | `1` when the run fails, is cancelled, or pauses; `130` on Ctrl-C (the run continues). |
| `machine delete` | `1` when the sandbox comes back without a teardown time, since it may still be running. |
| `mcp check` | `0` whenever the check ran; `1` only when it could not run. |
| `whoami` | `1` when no credential can reach the control plane. |
| `orchestration trigger fire` | `1` when the fire starts nothing or fails partway. |
| `agent tool call` | `1` when the tool reports an error. |
| Any command that asks, without a terminal and without `--yes` | `2`, naming the flag. |
