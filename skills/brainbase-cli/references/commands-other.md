Source: brainbase --help --json, @brainbase-labs/cli 0.70.5
Source: https://docs.brainbaselabs.com/cli/commands/auth; https://docs.brainbaselabs.com/cli/commands/login; https://docs.brainbaselabs.com/cli/commands/logout; https://docs.brainbaselabs.com/cli/commands/whoami; https://docs.brainbaselabs.com/cli/commands/token; https://docs.brainbaselabs.com/cli/authentication
Source: https://docs.brainbaselabs.com/cli/commands/team; https://docs.brainbaselabs.com/cli/commands/member; https://docs.brainbaselabs.com/cli/commands/model; https://docs.brainbaselabs.com/cli/commands/machine; https://docs.brainbaselabs.com/cli/commands/link; https://docs.brainbaselabs.com/cli/commands/unlink; https://docs.brainbaselabs.com/cli/commands/sync; https://docs.brainbaselabs.com/cli/commands/status; https://docs.brainbaselabs.com/cli/commands/run
Source: https://docs.brainbaselabs.com/cli/commands/board; https://docs.brainbaselabs.com/cli/commands/decide; https://docs.brainbaselabs.com/cli/commands/telemetry; https://docs.brainbaselabs.com/cli/commands/ui
Snapshot: 2026-12-01

# Account, tokens, teams, members, models, sandboxes, folder commands, Board, decide, telemetry, and the terminal app

## Contents

- `login` / `logout` / `whoami`
- `token create|list|rename|revoke|clear`
- `team list|create|update|delete`
- `member list`
- `model list`
- `machine list|delete`
- `link` / `unlink` / `status` / `sync` / `run`
- `board member list`, `board post create|get|list`
- `decide`
- `telemetry status|enable|disable`
- `ui`
- Where the other groups are documented

Every command takes the global flags `--json`, `--yes` (`-y`), `--help` (`-h`), and `--no-color`. Destructive here (marked so by the CLI): `token revoke`, `team delete`, and `machine delete`; `unlink` also asks first. Spends credits here: a `board post create --instruct` starts or steers work on its recipients, and `decide` bills the task or agent it runs for.

## `login` / `logout` / `whoami`

```bash
brainbase login                 # prints a code, opens the web app, waits for approval
brainbase whoami --json
brainbase logout
```

| Command | Flags | Notes |
| --- | --- | --- |
| `login` | `--web <url>` the web app to sign in with (default: `BRAINBASE_WEB_URL`, else `https://app.brainbaselabs.com`). | Prints a code, opens the web app in your browser, and waits for you to approve this device there. The session is saved in `~/.brainbase/auth.json` (mode `0600`). Ctrl-C saves nothing. |
| `logout` | none | Deletes `~/.brainbase/auth.json`. A token saved with `brainbase token create` stays; `brainbase token clear` forgets it. `--json`: `{"logged_out", "user"}`. |
| `whoami` | none | Names the credential the next command will send (`BRAINBASE_TOKEN`, the login session, or the saved token) and the account behind it. Exits 1 when none of them can reach the control plane. |

The login session carries full scopes; an expired access token is renewed with the stored refresh token. The CLI has its own session, so browser refreshes do not consume its refresh token. For CI and scripts use a token instead: `brainbase token create`, then `BRAINBASE_TOKEN`.

| `whoami --json` field | Meaning |
| --- | --- |
| `credential` | `env_pat`, `session`, `stored_pat`, or `null`. |
| `authenticated` | Whether the active credential can authenticate (false for a malformed or rejected PAT, which is still reported as `credential`). |
| `control_plane` | Whether the active credential is usable against the control plane. |
| `email` / `user_id` | Who it belongs to; `null` when unknown. |
| `expires_at` | Session access-token expiry; `null` unless `credential` is `session`. |
| `token_prefix` | Leading characters of the PAT in use; `null` for a session. |
| `control_plane_url` | Base URL requests go to (with a PAT: the default host or your override). |
| `session.present` / `session.expired` | Whether a session is saved and whether its access token is expired. |
| `session.refreshable` | True only for an expired session that can be renewed and has no recorded permanent refusal. |
| `session.refresh_error` | The last renewal failure, or `null`. |
| `stored_pat` | `{ present, name }` for the saved PAT, even when another credential wins. |
| `reason` | Explanation and next step when a credential cannot be used, else `null`. |

`agent env`, `agent init`, `orchestration init`, and `run` are local and need no sign-in. `BRAINBASE_SKIP_AUTH=1` skips the sign-in check commands run before they start, for development; server calls still need a credential.

## `token create|list|rename|revoke|clear`

Long-lived CLI keys (PATs, `bbpat_…`) for CI and scripts. Set one as `BRAINBASE_TOKEN` and it wins over `brainbase login` while it is set. Scope semantics: `references/control-plane-api.md` and `brainbase-permissions`.

```bash
brainbase token create --name ci-runner                    # scopes read,publish (the default)
brainbase token create --name dashboards --scopes read --json
brainbase token list --json
brainbase token rename <token-id> --name prod-ci
brainbase token revoke <token-id> --yes --json
brainbase token clear
```

| Command | Arguments and flags | Notes |
| --- | --- | --- |
| `token create` | `--name`, `-n <label>` (asked for when left out); `--scopes <list>` comma-separated from `read`, `publish`, `admin` (default `read,publish`). | Creates the token, saves it as this CLI's credential (`~/.brainbase/token.json`), and prints it once. `--json`: `{"id", "name", "prefix", "scopes", "token", "stored_at"}`. Send the printed value straight to a secret store; never paste it into a file or chat. |
| `token list` | none | Shows your CLI tokens. `--json`: every token, revoked ones included, with `this_cli` marking the one saved on this machine. |
| `token rename <id>` | `--name`, `-n <label>` (asked for when left out). | Labels are unique among your live tokens (at most 128 characters). A token's scopes are fixed when it is created. `--json`: `{"id", "name", "renamed"}`. |
| `token revoke <id>` | none | Destructive. Anything using the token stops working. When it is the token this CLI saved, the local copy is cleared too. Asks first; `--yes` skips the question and is required without a terminal. `--json`: `{"id", "name", "revoked", "local_token"}`. |
| `token clear` | none | Forgets the token saved on this machine (deletes `~/.brainbase/token.json`); it is not revoked and keeps working elsewhere. `--json`: `{"cleared"}`. |

Managing tokens needs a login session: `create`, `rename`, and `revoke` refuse a PAT, while `list` accepts a user-level PAT. `admin` grants nothing today. The docs' token page also describes `--scope` as an accepted spelling of `--scopes`; the 0.70.5 command list has only `--scopes`, so use that.

## `team list|create|update|delete`

An organization is your Brainbase account; a team is a group of agents inside it, and every agent belongs to one. This is where `--team <id>` values come from.

```bash
brainbase team list --org acme --json
brainbase team create "Customer support"
brainbase team update <team-id> --name "Support"
brainbase team delete <team-id> --org acme --yes
```

| Command | Arguments and flags | Notes |
| --- | --- | --- |
| `team list` | `--org <id\|slug>` only this organization. | Prints every organization you belong to with its teams and their ids. `--json`: one entry per organization, `{"org", "teams"}`, plus `"error"` for one that could not be loaded. |
| `team create [name]` | `--org <id\|slug>` (asked when you are in several); `--description`, `-d <value>`; `--icon <value>` an emoji. | Owners and admins only. Asks for a name when you leave it out, at a terminal. `--json` prints the team. |
| `team update <team>` | `team`: the team id. `--org <id\|slug>`; `--name <value>`; `--description`, `-d <value>` (an empty one clears it); `--icon <value>`. | Pass at least one of `--name`, `--description`, or `--icon`; anything left out stays as it is. `--json` prints the team. |
| `team delete <team>` | `team`: the team id. `--org <id\|slug>`. | Destructive. Deletes the team and every orchestration in it; its agents are kept, only taken out of the team. At a terminal it asks you to type the name; `--yes` skips that and is required without a terminal. `--json`: `{"id", "deleted", "orchestrations_deleted"}`. |

`team list` reports a partial read at exit 0: an organization whose teams cannot be loaded carries an `error` field (reason on stderr), so check that field when a pipeline needs every organization. The docs' team page still calls the group read-only and lists a `teams list` spelling; 0.70.5 has `team create|update|delete` and no `teams` alias.

## `member list`

```bash
brainbase member list --org acme --json     # {"org", "members"}
```

Lists the people in the organization you can see, with the emails `brainbase interface access --add` takes, their roles, and their teams. Flag: `--org <id|slug>` (picked automatically when you are in one organization). Owners and admins see everyone; anyone else sees the owners, the admins, themselves, and the people who share a team with them, as in the web app. `member ls` is not a command or alias in 0.70.5.

## `model list`

```bash
brainbase model list --json
```

Prints each model id you can use with its provider and marks the defaults. Use an id with `--model` on agent and task commands. No flags of its own. Which model fits which harness, and prices: `brainbase-llm-gateway`.

## `machine list|delete`

A machine is the sandbox a task runs in. It bills while it exists, so a sandbox left behind keeps costing until torn down. Providers, sizes, and prices: `brainbase-sandboxes`.

```bash
brainbase machine list
brainbase machine list --all --limit 200 --json
brainbase machine delete 3f9a2c1e --yes --json
```

| Command | Arguments and flags | Notes |
| --- | --- | --- |
| `machine list` | `--all` include sandboxes already torn down; `--limit <n>` (1-200, default 50). | Prints each sandbox with its id, provider, status, size, agent, and age. Torn-down sandboxes are kept for cost history and left out unless `--all`. `--json` prints the list of sandboxes. |
| `machine delete <machine>` | `machine`: the full id or its first 8 or more characters. | Destructive: anything not saved out of the sandbox is lost. At a terminal it asks first; `--yes` skips that, and without a terminal, or with `--json`, `--yes` is required. The row is kept for cost history. `--json` prints the sandbox as it stands after the teardown. Exits 1 when the sandbox comes back without a teardown time, since it may still be running. |

`machine ls` and `machine rm` are not commands or aliases in 0.70.5. Sandboxes kept booted for an agent's new tasks are `brainbase agent warm-sandboxes get|set` (`references/commands-agent.md`).

## `link` / `unlink` / `status` / `sync` / `run`

Folder-level commands with no group. They act on the folder you run them in.

```bash
brainbase link --agent <agent-id> --yes
brainbase link --agent <agent-id> --no-tracking
brainbase status --json
brainbase sync --yes
brainbase run bash .brainbase/entrypoint.sh
brainbase unlink --yes
```

| Command | Arguments and flags | Notes |
| --- | --- | --- |
| `link` | `--agent`, `-a <id>` the agent (asked for at a terminal when left out); `--no-tracking` do not route this folder's LLM traffic through Brainbase (no API key, harness config untouched). | Attaches this folder to an existing agent: writes the agent's id into `brainbase.agent.yaml` and, unless `--no-tracking`, points this folder's harness at Brainbase with a new API key so its conversations show up under the agent. The platform runs `link --agent <id> --yes` in every sandbox. |
| `unlink` | none | Disconnects this folder from its agent; the cloud agent stays. Revokes the folder's API key and restores the harness config tracking changed. Asks first; `--yes` skips the question. `--json`: the folder afterwards. |
| `status` | none | Shows what this folder is linked to: the linked agent, whether the cloud changed since the last sync, and the templates installed here. `--json`: `{"linked", "agent", "synced", "drift", "templates"}`. |
| `sync` | `--harness <id>` harness layout (default: the manifest's); `--scope <global\|project>` where registry templates install. | Brings in your team's latest changes: pulls the linked agent's cloud components into this folder's harness layout. |
| `run <command...>` | The program and its arguments. | Loads `.brainbase/secrets.env` into the environment and runs the command with it, passing every argument and the exit code through untouched (brainbase's own flags included). `brainbase run -- <command>` works too. |

`link`, `sync`, `agent pull`, and `agent push` keep the output they always had under `--json`, so test the exit code before parsing. `brainbase status` is the folder view; `brainbase agent status` compares manifest content in both directions (`references/commands-agent.md`). `run` returns your command's own code: `2` means no command was given, `127` that it was not found on `PATH` (`references/exit-codes.md`).

## `board`

The message board of a self-loop task tree. A self-loop lets a task spawn copies of itself; the task you started and every copy below it share one Board, and any task id in the tree names the same Board (`<task>` is its id, or 6 or more leading characters of a recent one). A login session or a PAT reads and posts as a person.

Two kinds of post: an update goes to the whole Board and wakes nobody; an instruction is delivered to each recipient as a follow-up message, so it starts or steers work (and therefore spends credits).

```bash
brainbase board member list 3f2a91c0 --json
brainbase board post list 3f2a91c0 --kind instruction --follow
brainbase board post get 3f2a91c0 <post-id> --json
brainbase board post create 3f2a91c0 --update "Vendor A and B prices confirmed; C pending."
brainbase board post create 3f2a91c0 --instruct "Re-check vendor C" --children
brainbase board post create 3f2a91c0 --update "Report attached." --file board/report.pdf
```

| Command | Flags | Notes |
| --- | --- | --- |
| `board member list <task>` | none | Every task in the tree, with its depth, status, and whether you can instruct it, and who you are reading as (a person, or one of the tasks). `--json`: `{"items": […], "you": …}`. |
| `board post list <task>` | `--limit <n>` (1-100, default 20; with `--follow`, how many to start from); `--kind <update\|instruction\|all>` (default `all`); `--follow`, `-f`. | Recent posts, oldest first, each with the files it attaches (name, size, and the path its agent's tasks open). `--follow` prints new posts as they land until Ctrl-C (exit 130), or until the Board refuses the read (exit 1). `--json` prints the page as the server sends it; with `--follow`, one post per line. |
| `board post get <task> <post>` | none | One post in full with the files it attaches, and for an instruction every recipient and whether it was delivered. `--json`: `{"post": …, "deliveries": […]}`; a post's files are its `attachments`. |
| `board post create <task>` | `--update <text>` (takes no recipients); `--instruct <text>`; `--to <task-id>` (repeatable, up to 100); `--broadcast`; `--children`; `--siblings`; `--file <shared-folder-path>` (repeatable, up to 10); `--idempotency-key <key>`. | Pass exactly one of `--update` or `--instruct`. An instruction needs exactly one of `--to`, `--broadcast`, `--children`, or `--siblings`. `--json` prints the post, its delivery counts, and the key. |

Recipients: `--broadcast` reaches the whole tree for a person or the root task, otherwise your siblings and their descendants. `--children` is everything below you (for a person, everything below the root). `--siblings` is the tasks beside you and only means something with a task's own credential. The server decides who may be instructed: an instruction aimed at your own parent or anything above it is refused with `instruction_not_permitted`, and a group that matches nobody with `board_no_recipients`.

Files: `--file` attaches a file already in the shared folder of the agent whose task you post through. Give its path in the folder: `board/report.pdf`, `Shared/board/report.pdf`, and `/workspace/Shared/board/report.pdf` name the same file. The post references the file rather than copying it, and an instruction with files can only go to tasks of that same agent. Upload first with `brainbase agent filesystem upload <local-file> board/ --agent <that agent>`. A file that is missing, a folder, or not available to every recipient refuses the post with `board_attachment_unavailable` and nothing is posted.

Retries: every post carries an idempotency key. When the outcome is unknown (a dropped connection, a 5xx) the error names the key; re-run the same command with `--idempotency-key <key>` and nothing is posted twice.

A delivered instruction means the harness accepted it, not that the model acted on it. The docs' board page still writes these commands as `board members`, `board posts`, `board read`, and `board post`; none of those is a command or alias in 0.70.5. The tree's shape is `brainbase task tree` (`references/commands-task.md`).

## `decide`

```bash
brainbase decide -q questions.json docs/
brainbase decide -q questions.json --jsonl tickets.jsonl --text-field body --resume
```

`brainbase decide [sources...]` answers decision-model questions over many files or rows, in a few requests. Items are read on this machine, sent in chunks to the decision models, and every answer is appended to a JSONL results file; stdout gets one JSON summary. `sources` are files or folders to judge (or `--items`, `--jsonl`, `--csv`). Inside a Brainbase task it bills `BB_TASK_KEY`; elsewhere the folder's linked agent or `--agent`. So it spends credits.

The command list documents no flags for `decide` beyond the ones in its examples and description; run `brainbase decide --help` for every option before scripting it.

## `telemetry status|enable|disable`

Anonymous usage data, per machine, saved in `~/.brainbase/telemetry.json`.

| Command | Notes |
| --- | --- |
| `telemetry status` | Shows whether usage data is sent, and what it is. `--json`: `{"enabled", "reason", "why", "notice"}`; `reason` is `env`, `do_not_track`, `config`, `sandbox`, or `development` when it is off. |
| `telemetry enable` | Sends anonymous usage data from this machine. `--json`: `{"enabled"}`. |
| `telemetry disable` | Stops sending usage data from this machine. `--json`: `{"enabled"}`. |

`BRAINBASE_TELEMETRY_DISABLED=1` or `DO_NOT_TRACK=1` also turn it off, whatever the saved setting.

## `ui`

`brainbase ui` opens the full-screen terminal app: agents, tasks, orchestrations, and sandboxes. It is also what `brainbase` opens with no arguments at a terminal. Browse agents and everything inside them, follow a task live and send it follow-ups, and manage orchestrations and sandboxes. Every change goes through the same calls as the matching command, and anything destructive asks first. Press `?` inside for keys, `ctrl-k` to jump anywhere, `q` to quit.

It needs a terminal (stdin and stdout) of at least 64×16 and is never opened when `CI` or `BRAINBASE_NON_INTERACTIVE` is set. An agent driving a shell cannot use it: run the matching command with `--json` instead.

## Where the other groups are documented

| Group | File |
| --- | --- |
| `agent …` lifecycle, pull and push, instructions, entrypoint, playbooks, skills, evaluations, versions, secrets, filesystem, memory, browser, runtime, warm sandboxes | `references/commands-agent.md` |
| `agent connect|disconnect`, `agent connection`, `agent surface`, `agent mcp`, `agent tool`, `agent app` | `references/commands-connections.md` |
| `task …` | `references/commands-task.md` |
| `orchestration …` | `references/commands-orchestration.md` |
| `interface …` | `references/commands-interface.md` |
| `benchmark …` | `references/commands-benchmark.md` |
| `template …`, `skill …`, top-level `mcp add|check` | `references/commands-registry.md` |
