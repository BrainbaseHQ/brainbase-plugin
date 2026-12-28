Source: brainbase --help --json, @brainbase-labs/cli 0.71.0 (command counts and the destructive list); 0.70.5 for the rest
Source: https://docs.brainbaselabs.com/cli/commands (command groups, global flags); https://docs.brainbaselabs.com/cli/scripting (`--json`, prompts, every command as data); https://docs.brainbaselabs.com/cli/reference/environment (non-interactive mode); https://docs.brainbaselabs.com/cli/installation
Snapshot: 2026-12-01

# Command shape, groups, global flags, `--json`, and destructive-command rules

## Contents

- Install, version, and the two binary names
- Command shape and groups
- Global flags
- Flags that recur across groups
- The `--json` contract
- Prompts, destructive commands, and non-interactive mode
- Old command names

## Install, version, and the two binary names

```bash
npm install -g @brainbase-labs/cli     # pnpm add -g @brainbase-labs/cli also works
brainbase --version                    # also: brainbase -v, brainbase version
brainbase --help
```

Requirements: Node.js 18 or newer, and a supported harness in the folder you manage (Claude Code, Codex, Kafka, Qwen Code, OpenCode, OpenClaw, Cursor, Factory Droid, Qoder, Pi). The package puts `brainbase` on your `PATH`, with `bb` as a shorter name for the same command: `bb task list` and `brainbase task list` are the same call.

`brainbase` with no arguments at a terminal opens the full-screen app (`brainbase ui`). `brainbase --help --json` prints every command with its arguments, flags, aliases, and examples; the docs' command reference is generated from it, and it is the way to check the installed build when a flag here is refused:

```bash
brainbase --help --json | jq -r '.commands[] | .usage'
```

## Command shape and groups

Commands read `brainbase <resource> [<sub-resource>…] <verb>`. Version 0.71.0 has 287 commands. No command in it carries an alias, so spell names out in full.

| Group | Summary (the CLI's own) | Commands | Detail |
| --- | --- | --- | --- |
| Account (no group) | — | `login`, `logout`, `whoami`, `link`, `unlink`, `status`, `sync`, `run`, `decide`, `ui` | `references/commands-other.md` |
| `agent` | Agents and everything inside them | `create`, `list`, `get`, `update`, `delete`, `use`, `open`, `init`, `pull`, `push`, `status`, `unpack`, `env`; sub-groups `instructions`, `entrypoint`, `playbook`, `skill`, `evaluation`, `version`, `secret`, `filesystem`, `memory`, `browser`, `runtime`, `warm-sandboxes` | `references/commands-agent.md` |
| `agent` (connections) | — | `connect`, `disconnect`, `connection list`; sub-groups `surface` (`chat`, `slack`, `meeting`, `github`, `linear`, `phone`), `mcp`, `tool`, `app` | `references/commands-connections.md` |
| `task` | Tasks: start one, follow it, message it, stop it | `create`, `list`, `get`, `logs`, `send`, `stop`, `tree`, `update`, `delete`; sub-group `files` | `references/commands-task.md` |
| `orchestration` | Orchestrations of agents | `init`, `create`, `list`, `get`, `update`, `use`, `pull`, `push`, `status`, `delete`; sub-groups `agent`, `edge`, `self-loop`, `schedule`, `trigger`, `decision`, `secret`, `mcp`, `memory` | `references/commands-orchestration.md` |
| `interface` | Dashboards for an agent: build them in a conversation, publish them, choose who can open them | `list`, `get`, `open`, `create`, `rename`, `access`, `threads`, `build`, `rebuild`, `upload`, `preview`, `publish`, `rollback`, `archive`, `unarchive`; sub-groups `address`, `build`, `release`, `version` | `references/commands-interface.md` |
| `benchmark` | Benchmarks: write test cases for an agent, run them, and compare the results | `init`, `validate`, `create`, `list`, `get`, `pull`, `push`, `export`, `import`, `publish`, `archive`, `restore`, `run`; sub-groups `run`, `result`, `diagnosis`, `attempt`, `artifact`, `baseline`, `history`, `revision` | `references/commands-benchmark.md` |
| `board` | A self-loop tree's message board | `member list`, `post create`, `post get`, `post list` | `references/commands-other.md` |
| `template` | Templates: a packed agent you can publish and install | `pack`, `publish`, `search`, `info`, `onboard`, `list`, `remove` | `references/commands-registry.md` |
| `skill` | Skills from GitHub, git or the Brainbase registry, installed here | `add`, `list`, `update`, `remove`, `search`, `info`, `publish` | `references/commands-registry.md` |
| `mcp` | Check MCP servers, or add one from the catalog (the agent's servers are `brainbase agent mcp`) | `add`, `check` | `references/commands-registry.md` |
| `team` | Teams inside your organizations | `list`, `create`, `update`, `delete` | `references/commands-other.md` |
| `member` | People in an organization | `list` | `references/commands-other.md` |
| `model` | Models you can pick | `list` | `references/commands-other.md` |
| `machine` | Sandboxes | `list`, `delete` | `references/commands-other.md` |
| `token` | Long-lived CLI keys (PATs) for CI and scripts | `create`, `list`, `rename`, `revoke`, `clear` | `references/commands-other.md` |
| `telemetry` | Anonymous usage data | `status`, `enable`, `disable` | `references/commands-other.md` |

## Global flags

Every command takes these four.

| Flag | Description |
| --- | --- |
| `--json` | Print the result as JSON on stdout; errors as `{"error": …}` on stderr. |
| `--yes`, `-y` | Skip confirmation prompts. |
| `--help`, `-h` | Show help for this command. |
| `--no-color` | Turn off colour. `NO_COLOR` does the same; `FORCE_COLOR` forces it on (or off with `0`); colour is off when `TERM` is `dumb`. |

The environment table mentions `--debug` (as what `BRAINBASE_DEBUG` behaves like), but the 0.70.5 global-flag list does not include it; set `BRAINBASE_DEBUG` to print request details and stack traces with errors.

## Flags that recur across groups

These are per-command flags, not global ones. Each reference file lists them per command; this table is for recognising the pattern.

| Flag | Where | Meaning |
| --- | --- | --- |
| `--agent`, `-a <id\|name>` | `agent` sub-resources, `task`, `interface`, `benchmark` | The agent to act on. Default: `BB_AGENT`, then the linked folder, then `brainbase agent use`, then a picker. On `task` commands other than `create` and `list` it only scopes a short task id; on `interface` commands other than `create` it only narrows the lookup. On `link` it is `--agent`, `-a <id>` (asked for at a terminal when left out). |
| `--orchestration`, `-o <id\|name>` | `orchestration` sub-resources, `get`, `update` | The orchestration to act on. Default: `BB_ORCHESTRATION`, then the linked folder, then `brainbase orchestration use`, then a picker. |
| `--org <id\|slug>`, `--team <id>` | `agent create|list`, `orchestration create|list`, `team …`, `member list` | Pick the organization and team. A team id alone is enough; asked at a terminal when there are several. |
| `--harness <id>`, `--scope <global\|project>` | `agent init|create|unpack`, `agent pull` (`--scope`), `sync`, `skill add|update|remove`, `template onboard`, `orchestration pull`, `orchestration agent create` | Harness layout and install location. |
| `--force` | `agent init`, `orchestration init`, `agent pull`, `agent push`, `orchestration pull`, `orchestration push`, `benchmark export`, `benchmark result export` | Overwrite: a manifest on init, local edits on pull, the cloud's conflicting changes on push, an existing file on export. |
| `--no-tracking` / `--track` | `link`, `agent pull`, `agent create` | Whether to route this folder's LLM traffic through Brainbase. |
| `--wait` / `--no-wait`, `--timeout <seconds>` | `task create`, `agent version list`, `agent connect`, `agent mcp connect`, `agent app connect`, `interface rebuild|preview|publish` | Whether to block on the outcome, and for how long. On `task create`, `--wait` exits 1 unless the task succeeded. |
| `--open` / `--no-open` | `agent connect`, `agent mcp connect`, `agent app connect`, `orchestration trigger add` | Whether to open the printed link in a browser (default at a terminal). |
| `--follow`, `-f` | `task logs`, `board post list` (and `--follow` without a short form on `task create` and `task send`) | Stay attached and print events or posts as they land. |
| `--idempotency-key <key>` | `interface create|build|rebuild|publish|rollback`, `board post create`, `orchestration trigger fire`, several `benchmark` writes | Replay a write whose answer was lost, without doing it twice. |
| `--dry-run` | `orchestration agent add|remove`, `agent version restore` | Show what would change; change nothing. |
| `--value-stdin` | `agent secret set`, `orchestration secret set` | Read a secret value from stdin, so it never appears in argv. |
| `--jsonl` | every `benchmark` command | JSON lines on stdout: an event per row, page, or update. |
| `--limit <n>`, `--cursor`, `--all` | list commands | Paging. On `machine list` and `template list`, `--all` instead means "include torn-down sandboxes" or "include other folders' installs"; on `orchestration list` it means every team of every organization. |

## The `--json` contract

- `--json` prints the result as JSON on stdout and nothing else. Errors and progress lines go to stderr, and the exit code says what kind of failure it was. It changes the shape of the output, not the outcome, and never turns a failure into a success.
- Most commands print an error as `{"error": {"code", "message", "hint"}}`.
- A few commands that existing automation reads keep the output they always had: `mcp check`, `agent pull`, `agent push`, `link`, and `sync`. They exit 1 for any failure, so test the exit code before parsing.
- Some commands exit non-zero and still print their normal payload with a field carrying the answer: `agent status --json` on an unlinked folder, and `whoami --json` with no credential.
- `mcp check` exits `0` whenever the probe ran, even if every server is unhealthy; read `check_status`.
- `--json` never prompts. A command that would ask a question needs `--yes` alongside it (exit `2` otherwise). The CLI's own description of `agent disconnect` records one exception: Slack and Meetings take `--json` as consent, as they always have.
- Streaming commands print NDJSON under `--json`: `task logs --follow`, `task create --follow`, `board post list --follow`, and `interface build` (events, then one `{"type":"result"}` line).

```bash
brainbase agent list --json | jq -r '.[].title'
```

## Prompts, destructive commands, and non-interactive mode

Commands that delete or replace something ask first. `--yes` (`-y`) answers for you. Without a terminal, or with `CI` or `BRAINBASE_NON_INTERACTIVE=1` set, such a command refuses unless `--yes` is given, so a script never hangs on a question; pickers become errors that name the flag to pass. The refusal is a usage error (exit `2`).

Commands the CLI marks `destructive` in 0.71.0:

| Group | Destructive commands |
| --- | --- |
| `agent` | `delete`, `disconnect`, `app remove`, `evaluation delete`, `evaluation run` (billable), `evaluation update`, `filesystem delete`, `improvement create`, `improvement update`, `mcp remove`, `playbook delete`, `secret unset`, `skill uninstall`, `surface phone release`, `surface phone whitelist remove`, `tool call`, `trigger remove`, `trigger test` (billable), `version pin`, `version release approve`, `version release reject`, `version restore`, `version unpin` |
| `task` | `delete`, `files delete` |
| `orchestration` | `delete`, `agent remove`, `edge remove`, `self-loop remove`, `schedule remove`, `schedule test` (billable), `trigger remove`, `trigger test` (billable), `decision set`, `secret unset`, `mcp remove`, `memory disable` |
| `interface` | `access`, `threads`, `address set`, `archive`, `unarchive`, `rollback`, `upload` |
| `benchmark` | `archive`, `restore`, `run cancel`, `attempt stop` |
| Other | `team delete`, `machine delete`, `token revoke`, `skill remove`, `template remove` |

Not marked, but treat the same way and confirm with the user: `unlink` (revokes the folder's API key), `agent push` (archives playbooks and evaluations the manifest dropped), `agent push --force`, `agent pull --force`, `orchestration push --force`, `orchestration pull --force`, `interface publish`, `skill add` over an existing skill, `agent surface phone purchase` (starts recurring charges and needs `--yes` even at a terminal), `orchestration trigger fire` (billable), and `agent trigger fire` (billable).

Three commands never take their target from the folder or the default, so a stray `--yes` cannot pick it: `agent delete <agent>`, `orchestration delete <orchestration>`, and `team delete <team>` name it explicitly.

`brainbase ui` is never opened when `CI` or `BRAINBASE_NON_INTERACTIVE` is set.

## Old command names

The skill's earlier snapshot (2026-11-03) used names the CLI has since replaced. None of the old names below appears in 0.70.5 as a command or as an alias; a few still appear in the docs' prose pages.

| Old | Current |
| --- | --- |
| `orch …` | `orchestration …` |
| `orchestration add-agent`, `orch add` | `orchestration agent create` (new agent) or `orchestration agent add` (existing agent) |
| `machine ls`, `machine rm` | `machine list`, `machine delete` |
| `member ls`, `members ls` | `member list` |
| `teams list` | `team list` |
| `task ls` | `task list` |
| `interface ls`; `interface versions|builds|releases <id>`; `interface address <id> <slug>` | `interface list`; `interface version list`, `interface build list`, `interface release list`; `interface address set` |
| `mcp list`, `mcp connect <name>` | `agent mcp list`, `agent mcp connect <name>` |
| `integrations …`, `integration …` | `agent app …` (`list`, `search`, `connect`, `remove`, `allow`, `ask`, `deny`, `action list`, `rule list`, `context create|end`) |
| `agent connections` | `agent connection list` |
| `agent versions list|show|diff|label|restore|pin|unpin` | `agent version list|get|diff|label|restore|pin|unpin` |
| `agent eval list`, `agent eval runs` | `agent evaluation list`, `agent evaluation run list` |
| `agent surface slack manifest`, `agent surface linear manifest` | `agent surface slack manifest get`, `agent surface linear manifest get` |
| `agent surface <surface> connect`, `agent surface <surface> disconnect` | `agent connect <surface>`, `agent disconnect <surface>` |
| `board members`, `board posts`, `board read`, `board post` | `board member list`, `board post list`, `board post get`, `board post create` |
| `token create --scope` | `token create --scopes` |
| `brainbase publish` | `brainbase agent push` |
