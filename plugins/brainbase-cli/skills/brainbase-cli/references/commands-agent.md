Source: https://docs.brainbaselabs.com/cli/commands (All commands); https://docs.brainbaselabs.com/cli/commands/agent; https://docs.brainbaselabs.com/cli/commands/link; https://docs.brainbaselabs.com/cli/commands/sync; https://docs.brainbaselabs.com/cli/commands/run; https://docs.brainbaselabs.com/cli/commands/status; https://docs.brainbaselabs.com/cli/concepts/agents; https://docs.brainbaselabs.com/cli/concepts/syncing; https://docs.brainbaselabs.com/cli/reference/agent-manifest; https://docs.brainbaselabs.com/cli/scripting
Source: brainbase --help --json, @brainbase-labs/cli 0.70.5
Snapshot: 2026-12-01

# `brainbase agent`: lifecycle, content, evaluations, versions, switches

## Contents

- Conventions: command shape, which agent, spend, and destructive commands
- `agent list`, `get`, `use`, `open`, `update`
- `agent init`, `agent create`
- `agent pull`, `agent push`, `agent status`
- `agent delete`
- `agent unpack`, `agent env`, and `brainbase run`
- `link`, `unlink`, `status`, `sync`, and tracking
- Runtime configuration in the manifest
- `agent instructions` and `agent entrypoint`
- `agent playbook`
- `agent skill`
- `agent secret`
- `agent evaluation`
- `agent version`
- `agent filesystem`
- `agent memory`, `agent browser`
- `agent runtime`, `agent warm-sandboxes`
- Names that changed since the 2026-11-03 snapshot

The committed `brainbase.agent.yaml` is the source of truth for a linked folder; `init`, `create`, `pull`, `push`, `status`, and `unpack` keep it and the cloud agent in sync. Every other command here reads or writes the cloud agent directly and needs no folder. Connections, surfaces, MCP servers, tools, and Pipedream apps (`agent connect|disconnect|connection|surface|mcp|tool|app`) are in `references/commands-connections.md`.

## Conventions

Commands read `brainbase <resource> [<sub-resource>…] <verb>`; `bb` is the same CLI under a shorter name. `brainbase --help --json` prints every command with its arguments, flags, and examples, and this file is condensed from it.

**Which agent.** Commands that take `--agent`, `-a <id|name>` resolve the agent in this order: the flag, `BB_AGENT`, the linked folder, the default set by `brainbase agent use`, then a picker at a terminal. Tables below leave `--agent` out; it applies to every command in the `instructions`, `entrypoint`, `playbook`, `skill`, `secret`, `evaluation`, `version`, `filesystem`, `memory`, `browser`, `runtime`, and `warm-sandboxes` groups, and to `get`, `open`, and `update`.

**Global flags.** Every command takes `--json` (result as JSON on stdout, errors on stderr), `--yes`/`-y` (skip confirmation prompts), `--help`/`-h`, and `--no-color`. Without a terminal, or with `CI` or `BRAINBASE_NON_INTERACTIVE=1` set, a command that would ask refuses unless `--yes` is given. Most commands print an error as `{"error": {"code", "message", "hint"}}`; `agent pull`, `agent push`, `link`, and `sync` keep the output they always had, so test the exit code before parsing.

**Spends credits.** Confirm with the user before running these.

| Command | What it costs |
| --- | --- |
| `agent evaluation run` | Starts a new task, billed like any task, then judges it. |
| `agent warm-sandboxes set --count <1-3>` | Each idle warm sandbox bills the agent's payer at the running sandbox rate, about 800 credits a day at size L. |
| Model-judged evaluations | Each finished turn scored by a judge spends credits (see `brainbase-evals`). |

**Destructive** (marked so in the CLI's own command list; each asks first, and needs `--yes` without a terminal): `agent delete`, `agent evaluation delete`, `agent evaluation update`, `agent evaluation run`, `agent filesystem delete`, `agent playbook delete`, `agent secret unset`, `agent skill uninstall`, `agent version pin`, `agent version restore`, `agent version unpin`. Also confirm before `agent push --force`, `agent pull --force`, and a push that archives evals or playbooks.

## `agent list`, `get`, `use`, `open`, `update`

```bash
brainbase agent list --all-teams --json
brainbase agent get "Refund desk"
brainbase agent use "Refund desk"
brainbase agent open
brainbase agent update --name "Refunds" --model <model-id>
```

| Command | What it does | Flags |
| --- | --- | --- |
| `agent list` | Each agent's name, slug, tagline, harness, sandbox, model, and id, with a count. `--json` prints one flat array, each row with `team_id` and its web app `url`. | `--org <id\|slug>`, `--team <id>`, `--all-teams` |
| `agent get [agent]` | Runtime, model, sandbox size, whether memory, browser, and filesystem are on, skills, MCP servers, how many secrets, the pinned version, and the web app link. Secret values and MCP env and header values are never printed, `--json` included. | `--agent` |
| `agent use [agent]` | Sets the default agent for later commands (used when `--agent` is absent, `BB_AGENT` is unset, and the folder is not linked). No argument shows a picker at a terminal. Saved per account in `~/.brainbase/bb.json`. | `--clear` forgets the default |
| `agent open [agent]` | Opens the agent's page in the browser and prints the link. Fails when the CLI does not know the web app address; set `BRAINBASE_WEB_URL`. | `--agent` |
| `agent update` | Changes only the fields you pass and prints the agent; pass at least one. A new runtime applies to new tasks, a new size to new sandboxes. | `--name <value>`, `--model <value>` (`default` clears it), `--runtime <harness>`, `--size <s\|m\|l>` |

`agent list` scope: `--team` picks one team; otherwise your only team, or a picker at a terminal; without a terminal, or with `--json` or `--all-teams`, every team in the organization. `--org` is asked for when you are in several.

`--runtime` takes one of `claude_code`, `codex`, `cursor`, `factory`, `opencode`, `pi`, `qoder`, `qwen` (0.71.0 no longer offers `kafka_cloud` on `agent create`, and suggests `pi` for new agents). Model ids come from `brainbase model list`.

## `agent init`, `agent create`

`agent init` writes a starter `brainbase.agent.yaml` and stops: no network, no login, no prompts, and the same flags give the same file. `--json` prints `{"path", "created", …}`. The file is unclaimed (no `id`) until `agent create` claims it.

| `agent init` flag | Description |
| --- | --- |
| `--name <value>` | Agent name. Defaults to the folder's name. |
| `--tagline <value>` | One-line description. |
| `--harness <id>` | Harness layout, such as `claude-code` or `codex`. |
| `--minimal` | The starter manifest (default). |
| `--full` | A commented template covering every block. |
| `--force` | Overwrite an existing manifest. |

`agent create [name]` works two ways:

- **With a name**, it creates the agent in the cloud and prints it, in your only team or the one `--org`/`--team` name (asked at a terminal when there are several). Without `--runtime`, `--model`, or `--size`, the server uses its defaults for your account. Warnings from a `--template` are printed after it.
- **With no name**, in a folder whose manifest has no `id`, it claims that manifest: creates the agent from it, writes the `id` back, uploads its instructions, skills, MCP servers, playbooks, and evals, and links the folder. `--from <dir>` claims that folder instead, writing a starter manifest first when it has none.

```bash
brainbase agent create "Refund desk"
brainbase agent create Researcher --template <creator/slug> --use
cat prompt.md | brainbase agent create Support --instructions -
brainbase agent create                      # claim this folder's manifest
brainbase agent create --from ./support-agent --track
```

| `agent create` flag | Applies to | Description |
| --- | --- | --- |
| `--org <id\|slug>`, `--team <id>` | both | Organization and team; a team id alone is enough. |
| `--template <creator/slug[@version]>` | named | Start from a registry template. |
| `--instructions <file\|->` | named | Instructions from a file, or `-` for stdin. |
| `--runtime <harness>` | named | Harness (same values as `agent update`). |
| `--model <value>` | named | Default model. |
| `--size <s\|m\|l>` | named | Sandbox size. |
| `--use` | named | Make it the default agent afterwards. |
| `--from <dir>` | claiming | Claim this folder's manifest (written first when missing). |
| `--harness <id>` | claiming | The harness this folder runs (default: the manifest's, else detected). |
| `--tagline <value>` | claiming | One-line description (default: the manifest's). |
| `--track` / `--no-tracking` | claiming | Route, or do not route, this folder's LLM traffic through Brainbase without asking. |

When claiming, top-level `machine_kind` and `default_model` in the manifest are applied at creation. The CLI verifies the control plane honored them; on a mismatch it still writes the new `id` (so a retry cannot create a duplicate) and exits non-zero.

## `agent pull`, `agent push`, `agent status`

`agent pull [id]` applies what changed in the cloud since this folder's last pull: instructions, playbooks, skills, MCP servers, evals, secrets, and the entrypoint. Supply `<id>` to pull an agent into an empty folder, or with `--force` to switch this folder to another agent. The platform runs this to boot every sandbox.

| `agent pull` flag | Description |
| --- | --- |
| `--force` | Take the cloud copy over local edits, or switch to another agent. |
| `--link` | Link this folder to `<id>` first, as `brainbase link --agent <id> --yes` would, in one process. Tracking is on unless `--no-tracking`. |
| `--no-tracking` | Do not route this folder's LLM traffic through Brainbase (no API key, harness config untouched). |
| `--run-entrypoint` | Run the agent's entrypoint after pulling (also `BRAINBASE_RUN_ENTRYPOINT=1`). |
| `--acp` | Write no native MCP config: the harness gets MCP servers through ACP. |
| `--scope <global\|project>` | Where registry templates install: this folder (`project`) or your home (`global`). |

Pull writes `.brainbase/secrets.env`, the resolved entrypoint at `.brainbase/entrypoint.sh`, and the harness MCP config including built-ins, so run it after connecting or disconnecting a surface to pick up or drop the matching built-in MCP server. Pull also materializes the cloud `machine_kind` and a non-null `default_model`, keeps an authored `default_model: null` when the cloud model is unset, and refuses to overwrite a locally edited runtime field without `--force`.

`agent push` uploads what changed here since the last pull: instructions, playbooks, skills, MCP servers, evals, secrets, the entrypoint, harness, and model. Its only flag is `--force` (overwrite the cloud's conflicting changes with the local copy).

Rules push applies:

- What the cloud has and this folder never pulled is kept, secrets included. A skill or MCP server is removed only when you delete it from `brainbase.agent.yaml`, and a secret only with `agent secret unset`.
- Push stops when the cloud changed the same thing; pull first, or `--force` to make the local copy win.
- The `evals` list is authoritative: an eval deleted from the manifest is archived in the cloud (past verdicts are kept, and re-adding the slug restores it). Push names what it will archive, and stops if the cloud holds an eval this checkout has not pulled. A manifest with no `evals` block, or `evals: []`, asserts nothing and leaves cloud evals alone.
- `default_model: null` clears the model override. A changed `machine_kind` is always blocked, `--force` included.
- A pinned agent keeps running its pinned version after a push; move the pin with `agent version pin <version>` or `agent version unpin`.

`agent status` compares this folder with the cloud agent and shows what would push, what would pull, and which manifest blocks are ignored, changing nothing. It takes no flags of its own; `--json` prints the whole report.

```bash
brainbase agent pull <agent-id> --link --yes
brainbase agent status --json
brainbase agent push
```

## `agent delete`

`agent delete <agent>` permanently deletes the agent and every task it has run; it cannot be undone. Name it by id or by name: it is never taken from the linked folder or the default agent. It asks first at a terminal; `--yes` skips that, and without a terminal, or with `--json`, `--yes` is required. `--json` prints `{"id", "kind", "name", "deleted"}`.

Stop the agent's running tasks first (`brainbase task list`, `brainbase task stop <task>`): a running task halts the delete partway. A self-loop tree that is still running, or whose stop has not finished, makes deletion return `enrollment_retained` naming the tree's root task; stop it with `brainbase task stop <root> --tree` and delete again. If the folder you ran in is linked to the deleted agent, run `brainbase unlink`.

## `agent unpack`, `agent env`, and `brainbase run`

`agent unpack` writes the claimed agent's skills, MCP servers, instructions, and files where the harness reads them (`CLAUDE.md`, `.claude/`, `.mcp.json`, and so on), from the manifest in this folder. The platform runs it in every sandbox. Layouts per harness: `references/harnesses-and-sync.md`.

| `agent unpack` flag | Description |
| --- | --- |
| `--harness <id>` | Harness layout to write (default: the manifest's). |
| `--acp` | Write no native MCP config: the harness gets MCP servers through ACP. |
| `--scope <global\|project>` | Where registry templates install. |

`agent env` prints this folder's secrets as shell exports, read from `.brainbase/secrets.env` (written by `agent pull`). `--shell <sh|fish>` picks the format (default: from `$SHELL`); `--json` prints the secrets as one object, so treat that output as secret.

`brainbase run <command...>` loads `.brainbase/secrets.env` into the environment and runs the command with it, passing every argument and the exit code through untouched (brainbase's own flags included). `brainbase run -- <command>` works too.

```bash
eval "$(brainbase agent env)"
brainbase agent env --shell fish | source
brainbase run bash .brainbase/entrypoint.sh
```

## `link`, `unlink`, `status`, `sync`, and tracking

| Command | What it does | Flags |
| --- | --- | --- |
| `brainbase link` | Attaches this folder to an existing agent: writes the agent's id into `brainbase.agent.yaml` and, unless `--no-tracking`, points this folder's harness at Brainbase with a new API key so its conversations show up under the agent. | `--agent`, `-a <id>` (asked for at a terminal when left out), `--no-tracking` |
| `brainbase unlink` | Disconnects this folder; the cloud agent stays. Revokes the folder's API key and restores the harness config tracking changed. Asks first; `--yes` skips the question. `--json` prints the folder afterwards. | none |
| `brainbase status` | The linked agent, whether the cloud changed since the last sync, and the templates installed here. `--json` prints `{"linked", "agent", "synced", "drift", "templates"}`. | none |
| `brainbase sync` | Pulls the linked agent's cloud components into this folder's harness layout, using the per-component hashes in `.brainbase/sync-state.json` and preserving local edits. | `--harness <id>`, `--scope <global\|project>` |

Tracking routes a harness's LLM traffic through Brainbase so sessions are searchable and attributed to the agent. Only `claude-code` and `codex` can be tracked; other harnesses reroute nothing even with tracking on. It is on by default at `link` (`--no-tracking` skips it) and opt-in when claiming with `agent create --track`. The proxy host is `BRAINBASE_PROXY_URL`; see `brainbase-llm-gateway`.

## Runtime configuration in the manifest

```yaml
schema: 1
machine_kind: daytona
default_model: <model-id>
runtime_mode: auto
self_delegation_concurrency_limit: 2
agent:
  name: Repo Assistant
```

| Field | Rule |
| --- | --- |
| `machine_kind` | Sandbox provider, applied when `agent create` claims the manifest. Immutable afterwards: a local change blocks push, and pull refuses to discard the edit without `--force`. A cloud-side change is pull drift to accept. |
| `default_model` | Omit to leave unmanaged, set a model id to create or update the override, `null` to clear it. Ids: up to 128 letters, digits, `.`, `_`, `-`, `:`, or `/`. If local and cloud both changed, push stops unless `--force`. |
| `runtime_mode` | `fixed` or `auto` (CLI 0.58.0 and later). Omit to preserve the remote mode. Pull writes the key only for remote Auto. An organization that is not enabled gets `runtime_auto_disabled`. Same setting as `agent runtime set --mode`. |
| `self_delegation_concurrency_limit` | Managed children at once across a new tree. `null` is Unlimited; omitted uses the global default of 4. A running tree keeps the limit it started with. Same setting as `agent runtime set --children`. |

Schedules are not agent-level: declare them in `brainbase-orchestration.yaml`. Field-by-field manifest reference: `references/agent-manifest.md`. Model ids: `brainbase-llm-gateway`. Providers and sizes: `brainbase-sandboxes`.

## `agent instructions` and `agent entrypoint`

The entrypoint is a bash script that runs in each task's sandbox before the agent starts. Both groups edit the cloud agent directly; in a linked folder, run `agent pull` afterwards so the manifest matches.

| Command | What it does |
| --- | --- |
| `agent instructions get` | Prints the instructions as plain text (nothing, with a note, when there are none). |
| `agent instructions set [text...]` | Replaces the whole text with the words given, or with `--file`, `-f <file\|->` (wins over words; `-` reads stdin). The same write `agent push` makes; refused when the agent changed since it was read. Prints how many characters were saved. |
| `agent instructions edit` | Opens the text in `$VISUAL` or `$EDITOR` (`vi` if neither) and saves on close. Nothing is saved if unchanged or the editor fails. Needs a terminal; in scripts use `set --file`. |
| `agent entrypoint get` | Prints the script as plain text. |
| `agent entrypoint set [text...]` | Replaces the script, with the same `--file`, `-f <file\|->` rule. Applies to sandboxes started afterwards. |
| `agent entrypoint edit` | Same editor behaviour as `instructions edit`. |
| `agent entrypoint clear` | Saves an empty script. It does not ask first; keep a copy with `brainbase agent entrypoint get > setup.sh`. |

In a manifest, `entrypoint` is a file, a list of commands, or inline text; `agent pull` resolves it into `.brainbase/entrypoint.sh` and only writes it. `--run-entrypoint` or `BRAINBASE_RUN_ENTRYPOINT=1` (sandboxes set it) executes it during the pull, with output in `.brainbase/entrypoint.log`.

## `agent playbook`

A playbook is named by its title (any case), slug, or id.

| Command | What it does | Flags |
| --- | --- | --- |
| `agent playbook list` | Title (with emoji), slug, and description. `--json` prints `[{"slug", "title", "description", "icon", "id", "body"}]`. | none |
| `agent playbook get <playbook>` | Title, description, and the full body. | none |
| `agent playbook create <title>` | Adds a playbook. Without `--file`, at a terminal, `$EDITOR` opens on an empty file; an empty body is refused. | `--file`, `-f <file\|->`, `--description`, `-d <value>`, `--icon <emoji>` |
| `agent playbook update <playbook>` | Only the fields you pass change. With no flags at all the body opens in `$EDITOR`; with only `--title`, `--description`, or `--icon` the body is kept. | `--file`, `-f`, `--description`, `-d`, `--icon`, `--title <value>` |
| `agent playbook delete <playbook>` | Archives it (it no longer appears in the list). Destructive: asks first; `--yes` required without a terminal. | none |

## `agent skill`

Registry skills installed on the cloud agent. Skills installed into a local folder are `brainbase skill …` (`references/commands-registry.md`).

| Command | What it does |
| --- | --- |
| `agent skill list` | Each installed registry skill as `creator/slug` with its version. `--json` prints `[{"skill", "version"}]`. |
| `agent skill install <creator/slug[@version]>` | Without a version, installs the latest published one and pins it. Installing a skill already there replaces its version. Fails when the registry has no such skill. |
| `agent skill uninstall <creator/slug>` | Destructive: asks first; `--yes` required without a terminal. A version after `@` is ignored. |

## `agent secret`

Values are never printed. Do not put a value on the command line; there is no flag for it.

| Command | What it does |
| --- | --- |
| `agent secret list` | The agent's own secret names, then the ones inherited from its orchestrations, with where each comes from. A name both define is listed once, as the agent's. `--json` prints `[{"name", "from"}]`. |
| `agent secret set <NAME>` | Name in `UPPER_SNAKE_CASE`. The value is read from stdin with `--value-stdin`, or asked for (hidden) at a terminal. |
| `agent secret unset <NAME>` | Destructive: asks first; `--yes` required without a terminal. Only the agent's own secrets; inherited ones are removed on the orchestration. |

```bash
<secret-manager-read-command> | brainbase agent secret set STRIPE_KEY --value-stdin
```

## `agent evaluation`

An evaluation is named by slug or id. The same rules apply as to the `evals:` block `agent push` sends, so an evaluation changed here should also be pulled into a linked folder before the next push. Concepts and verdict meaning: `brainbase-evals`.

| Command | What it does | Flags |
| --- | --- | --- |
| `agent evaluation list` | Each evaluation with whether it is on, its result shape, judge, and criteria. Archived ones are not scored and are left out by default. | `--archived` |
| `agent evaluation get <evaluation>` | Id, whether it is on, judge model or judge agent, result shape, allowed values, and full criteria. Works on archived ones too. | none |
| `agent evaluation create <slug>` | Needs criteria. Switched on unless `--disabled`. Slug is short kebab-case. | `--criteria <text>`, `--criteria-file <file\|->`, `--judge-model <id>`, `--output <binary\|rating\|classification>`, `--value <value>` (repeat, classification only), `--icon <emoji>`, `--disabled` |
| `agent evaluation update <evaluation>` | Marked destructive since 0.71.0. Only the flags you pass change; pass at least one. Switching to a classification needs `--value`, and leaving one clears its values. | the `create` flags except `--disabled`, plus `--slug <value>`, `--enable` / `--no-enable` |
| `agent evaluation delete <evaluation>` | Destructive: asks first. What it does depends on the installed CLI, so run `brainbase --version` first. 0.71.0 and later archive it: results and history are kept, and `agent evaluation restore <evaluation>` brings it back. 0.70.5 deletes its past results for good, with no restore. | none |
| `agent evaluation run <evaluation> [prompt...]` | Spends credits: starts a new task on the agent with the prompt and judges it. Asks first. Prints the task id. | `--prompt-file <file\|->`, `--model <id>` |
| `agent evaluation run list` | Verdicts newest first across all evaluations: pass, fail, a rating out of 5, or a category, with the task and the reasoning. | `--evaluation`, `-e <slug\|id>`, `--task-id <id>`, `--limit <n>` |

```bash
brainbase agent evaluation create politeness --criteria "Replies are polite and concise" --output binary
brainbase agent evaluation run politeness "A customer asks why their refund is late"
brainbase agent evaluation run list --task-id <task-id> --json
```

A task under blind human review shows one "evals hidden during human review" row in place of its verdicts. To stop an evaluation for a while on any version, switch it off with `agent evaluation update <evaluation> --no-enable` instead of deleting it. Removing its entry from the manifest and pushing archives it.

## `agent version`

Brainbase saves a version after each change to the agent. A version is named by number (`12` or `v12`), id, or label.

| Command | What it does | Flags |
| --- | --- | --- |
| `agent version list` | Every version newest first, with kind, label, when it was saved, and a summary; the pinned one is starred. | `--wait` (first wait until the latest edit is saved as a version), `--timeout <seconds>` (with `--wait`, default 120) |
| `agent version get <version>` | Number, id, kind, label, description, summary, when and by whom it was saved, where it came from, and whether new tasks run it. | none |
| `agent version diff <version> [other]` | One version: what it changed from the one before. Two: from the first to the second. Prints each changed section with added and removed lines and before-and-after values. | `--current` (compare with the newest) |
| `agent version label <version> [label...]` | The words after the version become its label; quotes are optional. What you leave out stays. | `--description`, `-d <value>`, `--clear-label`, `--clear-description` |
| `agent version restore <version>` | Destructive: puts instructions, skills, tools, and playbooks back to that version for everyone, saved as a new version. Asks first, and always previews, so a paused or missing version is refused before anything changes. | `--dry-run` (only list the warnings; needs no `--yes`) |
| `agent version pin <version>` | Destructive: new tasks run this version. Asks first. Moves the pin only from the one it read, so a pin someone changed meanwhile is refused. | none |
| `agent version unpin` | Destructive: new tasks follow the live configuration again. Asks first. An agent that is not pinned is left alone and the command succeeds. | none |

```bash
brainbase agent version list --wait
brainbase agent version diff 3 7
brainbase agent version restore 12 --dry-run
brainbase agent version pin 12 --yes
```

- A pin freezes instructions, entrypoint, installed skills, tools, playbooks, harness, and default model. Secrets, credentials, machine settings, permission rules, connections, and skill contents always stay current. Tasks already running keep the version they started with.
- After a push, run `agent version list --wait` before pinning the version you just made.
- A restore changes the cloud only: run `brainbase agent pull` afterwards in a linked folder, before editing or pushing again. A pinned agent keeps running its pinned version until unpinned.

## `agent filesystem`

The shared filesystem is a folder mounted at `/workspace/Shared` in every task of the agent, including the copies a self-loop agent spawns. It is off on a new agent.

| Command | What it does | Flags |
| --- | --- | --- |
| `agent filesystem status` | Whether it is on. `--json` prints `{"agent_id", "shared_folder_enabled"}`. | none |
| `agent filesystem enable` / `disable` | On: tasks created from now on mount it; running tasks keep the sandbox they have. Off: new tasks do not mount it; its files are kept. | none |
| `agent filesystem list [path]` | Names and types under the folder (default: the root) as a tree. `--json` prints the tree as the server sent it, every page joined. | `--depth <0-12>`, `--sizes` (`--sizes=false` never reads sizes) |
| `agent filesystem get <path>` | Writes the file to stdout exactly as stored, so binary files can be piped. `--json` needs `--output` and prints `{"path", "output", "size"}`. | `--output`, `-o <file>` |
| `agent filesystem upload <file> [path]` | One local file, 25 MB at most, under its own name at the root, or to `<path>`; a `<path>` ending in `/` names a folder. An existing file there is replaced. | none |
| `agent filesystem delete <path>` | Destructive: deletes it for every task of the agent; a folder goes with everything in it. Asks first; `--yes` required without a terminal or with `--json`. `--json` prints `{"path", "deleted"}`. | none |

`list` details: `--depth 1` lists one folder, following its pages (up to 100); a tree cut short says so. `--sizes` reads file sizes with a three-second budget, and listings of up to eight files try that on their own. A size that could not be read is left out of the text and `null` in `--json`, never 0.

## `agent memory`, `agent browser`

Each group has `status`, `enable`, and `disable`, and takes only `--agent`. The switch applies to new tasks of the agent.

| Group | `--json` shape | Note |
| --- | --- | --- |
| `agent memory status\|enable\|disable` | `{"agent_id", "memory_enabled"}` | Turning memory off keeps what the agent remembered. See `brainbase-memory`. |
| `agent browser status\|enable\|disable` | `{"agent_id", "browser_enabled"}` | See `brainbase-tools`. |

## `agent runtime`, `agent warm-sandboxes`

`agent runtime get|set` reads and changes the self-loop runtime settings, also set on the agent's Swarms page in the web app, without editing the manifest. To let an agent spawn copies of itself at all, it needs a self-loop in an orchestration: `brainbase orchestration self-loop set <member>`. `--json` prints `{"agent_id", "runtime_mode", "children_running_at_once", "self_delegation_concurrency_supported", "shared_folder_enabled"}`.

| `agent runtime set` flag | Description |
| --- | --- |
| `--mode <fixed\|auto>` | `fixed`: copies run on the agent's own harness and model. `auto`: the task picks them per copy. |
| `--children <n\|unlimited\|default>` | How many copies may run at once; `default` clears the agent's own limit. A tree that is already running keeps the limit it started with. |
| `--shared-folder <on\|off>` | Mount the agent's shared folder in its tasks. |

`set` changes only what you pass; with no flags it shows the settings, as `get` does.

`agent warm-sandboxes get|set` controls how many booted sandboxes the agent keeps ready, 0 to 3. A new task by anyone who may run the agent takes a ready one and starts in seconds. Each idle one bills the agent's payer at the running sandbox rate, about 800 credits a day at size L, so confirm before raising the count. Not available for GPU, pinned, shared-folder, or non-default-provider agents, or on every account yet. `--json` prints `{"agent_id", "size", "ready", "booting"}`, and `"max_size"` when reported.

| `agent warm-sandboxes set` flag | Description |
| --- | --- |
| `--count <0-3\|off>` | How many to keep ready; `0` or `off` turns them off. With no `--count` it shows the setting, as `get` does. |

## Names that changed since the 2026-11-03 snapshot

The 0.70.5 command list carries no aliases for these older names, so use the current ones.

| Older name | Current command |
| --- | --- |
| `agent versions list\|diff\|label\|restore\|pin\|unpin` | `agent version list\|diff\|label\|restore\|pin\|unpin` |
| `agent versions show <version>` | `agent version get <version>` |
| `agent eval list` | `agent evaluation list` |
| `agent eval runs` | `agent evaluation run list` |
| `agent create --name <name>` | `agent create <name>` (creates directly), or `agent init --name <name>` then `agent create` (claims the folder) |
| `agent connections` | `agent connection list` (see `references/commands-connections.md`) |
