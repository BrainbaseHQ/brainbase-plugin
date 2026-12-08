Source: https://docs.brainbaselabs.com/cli/commands (All commands); https://docs.brainbaselabs.com/cli/commands/agent; https://docs.brainbaselabs.com/cli/concepts/connecting; https://docs.brainbaselabs.com/cli/commands/mcp; https://docs.brainbaselabs.com/cli/commands/integrations; https://docs.brainbaselabs.com/docs/primitives/surfaces; https://docs.brainbaselabs.com/docs/primitives/tools; https://docs.brainbaselabs.com/cli/scripting
Source: brainbase --help --json, @brainbase-labs/cli 0.70.5
Snapshot: 2026-12-01

# Connections: `agent connect|disconnect|connection|surface|mcp|tool|app`, `mcp`

## Contents

- Conventions: which agent, credentials, spend, and destructive commands
- `agent connection list` and `agent surface list`
- `agent connect <what>`
- `agent disconnect <what>`
- `agent surface <surface> …` (chat, slack, github, linear, meeting, phone)
- Per-surface walkthroughs
- `agent mcp …`
- `agent tool list|call`
- `brainbase mcp add` and `brainbase mcp check`
- `agent app …` (Pipedream apps, rules, contexts)
- Asserting connections in CI
- Names that changed since the 2026-11-03 snapshot

What a surface does, and the console side, belongs to `brainbase-surfaces`; MCP servers and Pipedream apps as concepts belong to `brainbase-tools`; Allow, Ask, and Deny as a model belong to `brainbase-permissions`. Command syntax is here. The rest of `brainbase agent` is in `references/commands-agent.md`.

## Conventions

Commands read `brainbase <resource> [<sub-resource>…] <verb>`; `bb` is the same CLI under a shorter name.

**Which agent.** Every command here except `agent app search`, `agent mcp search`, `agent app context end`, and `brainbase mcp check` takes `--agent`, `-a <id|name>`. Without it the agent is `BB_AGENT`, then the linked folder, then the default set by `brainbase agent use`, then a picker at a terminal. Tables below leave `--agent` out.

**Global flags.** `--json` (result on stdout, errors on stderr), `--yes`/`-y`, `--help`/`-h`, `--no-color`. Without a terminal, or with `CI` or `BRAINBASE_NON_INTERACTIVE=1`, a command that would ask refuses unless `--yes` is given.

**Needs a `brainbase login` session, not a token.** The command list says so for `agent surface linear manifest get`, `agent surface linear reconnect`, `agent surface phone search|purchase|release`, and `agent app context create` (which also refuses saved PATs). The Connecting integrations page adds connecting GitHub or Linear and disconnecting Linear, because those go through the web app, which holds the provider credentials. Unset `BRAINBASE_TOKEN` for them. Status, settings, Slack, meetings, chat, and the phone whitelist accept a PAT.

**Spends credits or money.** `agent surface phone purchase` and `agent connect phone --number …` buy a number that is billed monthly. `agent tool call` runs a real tool with the agent's stored sign-in. Confirm with the user first.

**Destructive** (marked so in the CLI's own command list): `agent disconnect`, `agent app remove`, `agent mcp remove`, `agent tool call`, `agent surface phone release`, `agent surface phone whitelist remove`. `agent surface phone purchase` is not marked destructive but needs `--yes` every time.

## `agent connection list` and `agent surface list`

Both are read-only.

| Command | What it prints |
| --- | --- |
| `agent connection list` | Each surface and whether it is connected, with the command that connects or disconnects it. `--json` prints `{linked, agent_id, integrations}`. |
| `agent surface list` | Each surface, such as Slack or meetings, and whether it is connected. Surfaces the CLI cannot manage say why, or that they are set up in the web app. |

A connected line names the identity behind it: the Slack workspace, the GitHub account, the Linear workspace, the meeting bot's name, or the phone number. The list reads the installation records directly, so it covers chat and phone and omits memory and browser, which are switches (`agent memory`, `agent browser`), not connections. Whether Slack, meeting, GitHub, and Linear are connected decides which built-in MCP servers `agent unpack` installs.

## `agent connect <what>`

`<what>` is a surface (`chat`, `slack`, `meeting`, `github`, `linear`, or `phone`), one of the agent's MCP servers, or a Pipedream app.

| `<what>` | What happens |
| --- | --- |
| `slack` | With no token it sets up the agent's own Slack app (at a terminal), or prints a single-use link to set it up in the browser. `--bot-token` and `--signing-secret` save an existing app instead. |
| `meeting` | Takes `--bot-name` (and optionally `--bot-image-url`). No third-party handshake. |
| `github`, `linear` | Open the provider's install in a browser and wait until the installation is live. |
| `phone` | Buys `--number` (needs `--yes`). Billed monthly. |
| `chat` | Switches chat on. |
| an MCP server name | Signs in to its OAuth, as `agent mcp connect` does. |
| any other name | Adds that Pipedream app and connects its account, as `agent app connect` does. |

```bash
brainbase agent connect slack
brainbase agent connect slack --json            # pending link, no waiting
brainbase agent connect meeting --bot-name "Notetaker"
brainbase agent connect github --app-name "Release Bot" --github-org <org-slug>
brainbase agent connect linear --client-id <client-id>
brainbase agent connect linear --mcp --no-open  # the MCP server named linear, not the surface
brainbase agent connect phone --number <e164-number> --yes
```

| Flag | Applies to | Description |
| --- | --- | --- |
| `--open` / `--no-open` | browser steps | Open the link in a browser (default at a terminal), or only print it. |
| `--wait` / `--no-wait` | browser steps | Wait until it is connected (default), or return once the link is printed. |
| `--timeout <seconds>` | Slack link, GitHub, Linear | Seconds to wait for a browser step. |
| `--mcp` | any | Treat the name as an MCP server even if it is also a surface name. |
| `--app` | any | Treat the name as a Pipedream app. |
| `--bot-token <token>` | slack | An existing app's bot token. Also `BRAINBASE_SLACK_BOT_TOKEN`, or stdin JSON. |
| `--signing-secret <secret>` | slack | Its signing secret. Also `BRAINBASE_SLACK_SIGNING_SECRET`, or stdin JSON. |
| `--app-id <id>` | slack | The app's id. |
| `--app-name <name>` | slack, github | The app's name. |
| `--bot-name <name>` | meeting | The bot's display name. |
| `--bot-image-url <url>` | meeting | The bot's picture. |
| `--github-org <slug>` | github | The organization to install the app on. |
| `--client-id <id>` | linear | The OAuth app's client id. |
| `--client-secret <secret>` | linear | Its client secret. Also `BRAINBASE_LINEAR_CLIENT_SECRET`, or stdin. |
| `--webhook-signing-secret <secret>` | linear | Its webhook signing secret. Also `BRAINBASE_LINEAR_WEBHOOK_SIGNING_SECRET`, or stdin. |
| `--number <e164>` | phone | The number to buy, from `agent surface phone search` (needs `--yes`). |

Secrets are typed in the browser or passed by environment variable or stdin, never echoed. Prefer the link flow, or stdin and environment variables, over the secret flags: anything on a command line is visible through `ps` and lands in shell history. `--json` returns a pending link without waiting, so an agent can hand the link to a person and poll `agent surface list` or run the matching `wait` command.

Saving an existing Slack app without putting values in history (the Connecting integrations page's recipes, which still apply to the token path):

```bash
# typed in, without echoing (printf + read -rs is the portable spelling)
printf 'Slack bot token: ' >&2;      read -rs BRAINBASE_SLACK_BOT_TOKEN;      echo >&2
printf 'Slack signing secret: ' >&2; read -rs BRAINBASE_SLACK_SIGNING_SECRET; echo >&2
export BRAINBASE_SLACK_BOT_TOKEN BRAINBASE_SLACK_SIGNING_SECRET
brainbase agent connect slack

# from a secret manager: assign before exporting, so a failed command cannot hand over an empty value
BRAINBASE_SLACK_BOT_TOKEN=$(<secret-manager-read-command>) || exit 1
BRAINBASE_SLACK_SIGNING_SECRET=$(<secret-manager-read-command>) || exit 1
export BRAINBASE_SLACK_BOT_TOKEN BRAINBASE_SLACK_SIGNING_SECRET
brainbase agent connect slack

# both values as JSON on stdin: {"bot_token":"…","signing_secret":"…"}
<secret-manager-read-command> | brainbase agent connect slack
```

On the token path the control plane validates the token against Slack before storing anything and reads the workspace identity from Slack's answer; re-running rotates the stored credentials in place. `BRAINBASE_STDIN_TIMEOUT_MS` (default 5000) bounds how long stdin may stay silent.

## `agent disconnect <what>`

Disconnects a surface (`slack`, `meeting`, `github`, `linear`, `chat`; `phone` releases its paid number), or a Pipedream app's connected account. Destructive: it asks first, and `--yes` skips the question. Slack and meetings take `--json` as consent; everything else needs `--yes` without a terminal.

| Flag | Description |
| --- | --- |
| `--app` | Treat the name as a Pipedream app. |
| `--account <id>` | Which account, when the app has several. |

```bash
brainbase agent disconnect slack --yes
brainbase agent disconnect gmail --account <account-id> --yes
```

Disconnecting Slack makes Brainbase forget the credentials; it does not revoke them at Slack, so rotate a leaked token in Slack. Releasing a phone number may be permanent. After connecting or disconnecting a surface, run `agent pull` in a linked folder to pick up or drop the matching built-in MCP server.

## `agent surface <surface> …`

Every surface has `status` (whether it is connected, its settings, and the identity and capabilities reported, never a secret) and `configure` (saves only the settings you pass, then prints the normalized result; pass at least one; switches take `true` or `false`). Connecting and disconnecting are `agent connect <surface>` and `agent disconnect <surface>`.

| Command | Flags and behaviour |
| --- | --- |
| `agent surface chat status` | none |
| `agent surface chat configure` | `--enabled <true\|false>` (whether people can chat with the agent), `--models <list>` (models people may pick, comma-separated; empty clears), `--prompts-file <file>` (starter prompts: a JSON array of strings or `{text, icon}`), `--computer-panel <true\|false>`, `--tabs <list>` (computer panel tabs, comma-separated; empty clears) |
| `agent surface slack status` | none |
| `agent surface slack configure` | `--stop-policy <task_starter\|any_instructor>` (who may stop a task), `--tool-approval <autonomous\|interactive>` |
| `agent surface slack manifest get` | Prints a Slack app manifest wired to this agent as JSON, to paste at api.slack.com/apps. `--app-name <name>` (default "AI Agent"), `--description <text>`, `--background-color <hex>`, `--output`, `-o <file>` (then the path is printed) |
| `agent surface slack wait` | Resumes waiting on the link `agent connect slack` handed out until Slack is connected, the link expires, or the wait ends. `--request <id>` (required: the connect request id), `--timeout <seconds>` (default 600) |
| `agent surface github status` | `--installation <id>` reads one installation exactly, such as a pending one |
| `agent surface github configure` | Applies to the connected installation. Each takes `true` or `false`: `--auto-review` (review pull requests automatically), `--mention-chat` (answer @mentions), `--review-on-push` (review again on every push), `--blind-to-other-bots` (ignore other bots' comments), `--require-posted-review` (always post a review), `--allow-push` (let the agent push commits) |
| `agent surface github wait` | Follows the installation `agent connect github` started until it is connected. `--installation <id>` (default: the pending one), `--timeout <seconds>` (default 600) |
| `agent surface linear status` | `--installation <id>` |
| `agent surface linear configure` | Applies to the connected installation. `--respond-to-every-comment <true\|false>` (answer every comment, not only mentions) |
| `agent surface linear manifest get` | Prints the manifest for a Linear app wired to this agent, and the link where you create the app. `--output`, `-o <file>`, `--open` (open that Linear page). Login session only. |
| `agent surface linear reconnect` | Starts Linear's OAuth again with the client id the current installation has, so a revoked or expired install comes back. `--client-secret`, `--webhook-signing-secret` (or the `BRAINBASE_LINEAR_*` variables, stdin JSON, or a masked prompt), `--timeout <seconds>` (default 600), `--open`/`--no-open`, `--wait`/`--no-wait`. Login session only. |
| `agent surface linear wait` | Follows the installation `agent connect linear` started. `--installation <id>`, `--timeout <seconds>` (default 600) |
| `agent surface meeting status` | none |
| `agent surface meeting configure` | `--bot-name <name>`, `--bot-image-url <url>`, `--vision <true\|false>` (let the bot see shared screens), `--agent-delegation <true\|false>` (let the bot hand work to the agent) |
| `agent surface meeting image upload <file>` | A PNG, JPEG, GIF, or WebP of at most 2 MiB (checked from its content, not its name) becomes the bot image. |
| `agent surface meeting image clear` | The bot joins meetings with the default picture again. |
| `agent surface meeting calendar status` | The bot's calendar address; invite it to a meeting and the bot joins. |
| `agent surface meeting calendar create` | Gives the bot a calendar address. `--lead-minutes <minutes>` |
| `agent surface meeting calendar configure` | `--lead-minutes <minutes>` (required): how long before a meeting the bot joins; the server rounds and clamps to 10–1440. |
| `agent surface phone status` | none |
| `agent surface phone configure` | `--greeting <text>`: what the agent says when it answers (empty is valid) |
| `agent surface phone search` | Numbers the agent can buy. `--country <ISO2>` (default `US`), `--area-code <digits>`, `--contains <pattern>`. Login session only. |
| `agent surface phone purchase <number>` | Starts recurring monthly charges, so it needs `--yes` even at a terminal and with `--json`. Tried once, never retried. Login session only. |
| `agent surface phone release` | Destructive: the number stops ringing and its charges stop; you may not get it back. Needs `--yes` even at a terminal and with `--json`. Login session only. |
| `agent surface phone whitelist list` | Each allowed number with its label and entry id. |
| `agent surface phone whitelist add <number>` | `--label <text>`. The number is sent as typed and normalized by the server. |
| `agent surface phone whitelist remove <entry>` | Takes the entry id. One step: it does not ask, and `--yes` is accepted for scripts that pass it everywhere. |

A wait (`slack wait`, `github wait`, `linear wait`) ends when the installation is connected, revoked, or failed; Ctrl-C stops waiting, and the browser step can still finish.

Phone safety: if the answer to a purchase is lost, the command reads the phone status back and reports an unknown outcome (`purchase_outcome_unknown`) unless that number is connected. Check `brainbase agent surface phone status` before buying again, or the user may pay for two numbers. `release` reads the status back and refuses to report success while a number is still connected.

## Per-surface walkthroughs

- **Slack, link flow.** `brainbase agent connect slack` at a terminal sets up the agent's own Slack app; with `--json` it returns a single-use link for a person to finish in the browser. Resume with `brainbase agent surface slack wait --request <id>`, or poll `agent surface list`.
- **Slack, existing app.** `brainbase agent surface slack manifest get --app-name "Release Bot" --output slack-manifest.json`, paste it into Slack's app builder, install the app, then run `brainbase agent connect slack` with the bot token and signing secret supplied by environment variable or stdin.
- **Meeting.** `brainbase agent connect meeting --bot-name "Notetaker"`, then optionally `agent surface meeting image upload <file>` and `agent surface meeting calendar create`.
- **GitHub.** `brainbase agent connect github`; in CI, `brainbase agent connect github --json`, hand the link on, then `brainbase agent surface github wait --installation <id>`. `--app-name` and `--github-org` apply only when the agent has no GitHub App yet. An agent that is already connected is reported as it is.
- **Linear.** `brainbase agent surface linear manifest get --open`, create the OAuth app in Linear, then `brainbase agent connect linear --client-id <client-id>` with the two secrets by environment variable or stdin, and approve in the browser. `brainbase agent surface linear reconnect` reuses the stored client id.
- **Phone.** `brainbase agent surface phone search --area-code 415`, `brainbase agent surface phone purchase <number> --yes`, `brainbase agent surface phone whitelist add <number> --label "On-call"`, and `brainbase agent surface phone release --yes` to give the number up.

## `agent mcp …`

The agent's own MCP servers on the cloud agent, and their sign-in. Declaring a server in `brainbase.agent.yaml` and pushing it configures it; for an OAuth-backed server it does not authorize it.

| Command | What it does | Flags |
| --- | --- | --- |
| `agent mcp list` | Each server with whether it is on, whether it needs OAuth and when its sign-in lapses, its last check result, and the orchestration it is inherited from. `--json` prints `{linked, agent_id, servers}`. | none |
| `agent mcp search <query...>` | Searches the MCP Registry, Pipedream, and Brainbase catalogs; needs no agent. Each result says whether it needs authorization and the command that adds it. A source that fails is named on stderr and the others still answer. `--json` prints `{results, errors}`. | `--source <registry\|pipedream\|brainbase>` (repeatable), `--limit <1-50>` (per source) |
| `agent mcp add <name>` | Saves the server on the cloud agent at once, or changes one. Fields you leave out keep their current value, so a server added in the web app keeps its headers and sign-in. | `--url <value>` (remote), `--command <value>` (local stdio), `--arg <value>` (repeatable, for `--command`), `--disabled` / `--no-disabled` |
| `agent mcp connect <name>` | Prints a single-use link to the server's OAuth consent screen, opens it at a terminal, and waits until the sign-in finishes. Running it again replaces the grant. `--json` prints `{link_id, url, expires_at, server}` without waiting. | `--open`/`--no-open`, `--wait`/`--no-wait` |
| `agent mcp enable <name>` | Switches the server on; other fields are left as they are. | none |
| `agent mcp disable <name>` | Switches it off: the agent stops seeing its tools, and its settings and sign-in are kept. | none |
| `agent mcp remove <name>` | Destructive: asks first; `--yes` skips the question. Its tools are no longer available to the agent. | none |

```bash
brainbase agent mcp search issue tracker --source registry --limit 5
brainbase agent mcp add exa --url https://mcp.exa.ai/mcp
brainbase agent mcp add files --command npx --arg -y --arg @modelcontextprotocol/server-filesystem --arg /workspace --disabled
brainbase agent mcp connect notion --no-open --no-wait
brainbase agent mcp list --json
```

- `agent mcp connect` works only on the agent's own servers: one inherited from an orchestration is authorized in the web app. The link works once and, per the docs, expires after ten minutes; Ctrl-C stops the wait but not the link. `brainbase agent connect <name>` does the same for a name that is not a surface.
- In `agent mcp list` output, URLs are printed without their query string, commands without their arguments, and upstream errors shortened, since any of them can hold a key. Tokens are never returned.
- `agent mcp add` changes the cloud agent directly. To add a catalog server to the local manifest for `agent push` instead, use `brainbase mcp add <registry-name>`. In a linked folder, run `agent pull` after a cloud-side change so the next push does not conflict.
- `list` reports what the cloud holds; whether the sandbox can reach the servers right now is `brainbase mcp check`, run inside a task.

## `agent tool list|call`

Both go through the Brainbase MCP proxy with the agent's stored sign-in, as the agent would in a task; the terminal never holds the server's credentials. `BRAINBASE_MCP_PROXY_URL` overrides the proxy for a self-hosted deployment.

| Command | What it does | Flags |
| --- | --- | --- |
| `agent tool list [server]` | Asks each remote MCP server for its tools. Local (stdio) servers, servers that are off, and servers not signed in are skipped; one server failing does not hide the others. `--json` prints `{tools, problems}`, with each tool's input schema. | `--server`, `-s <value>`, `--timeout <seconds>` (default 120) |
| `agent tool call <server> <tool>` | Destructive: calls the tool for real. A tool that does not say it only reads asks for confirmation first; `--yes` skips it. Missing required arguments are named before anything is sent. A tool that reports an error exits 1 with its message. `--json` prints the MCP result with `{server, tool, arguments}`. | `--arg <key=value>` (repeatable, typed by the tool's schema), `--args <json>`, `--args-file <file\|->`, `--timeout <seconds>` (default 120) |

`--arg` wins over the JSON for the same key.

```bash
brainbase agent tool list exa --json
brainbase agent tool call exa web_search_exa --arg query="Brainbase Labs" --arg numResults=3
brainbase agent tool call linear create_issue --args-file issue.json --yes
```

## `brainbase mcp add` and `brainbase mcp check`

The top-level `mcp` group works on the folder, not the cloud agent.

| Command | What it does | Flags |
| --- | --- | --- |
| `brainbase mcp add <registry-name>` | Looks the server up by its exact catalog name (see `agent mcp search`) and writes its remote URL into `brainbase.agent.yaml`; `agent push` sends it. Asks first at a terminal; `--yes` skips the question. `--json` prints `{"kind", "name", "url", "file", "requires_auth"}`. | `--name <local-name>` (default: the last part of the catalog name), `--agent <id>` (refuse unless this folder's manifest belongs to this agent) |
| `brainbase mcp check` | Probes every enabled remote server in the harness config this folder has (written by `agent pull`), through the Brainbase proxy. `--json` prints `{"check_status", "servers"}`. Sandboxes run this at boot. | none |

`mcp check` exits 0 whenever the check ran, even when servers are unhealthy, and 1 only when it could not run; in that case it prints plain text on stderr with no JSON. `BRAINBASE_MCP_CHECK_TIMEOUT_MS` sets how long it waits for each server. Reach for it when a tool call fails rather than a tool being missing.

## `agent app …`

Pipedream apps, such as Gmail, their connected accounts, and the Allow, Ask, and Deny rules for what they do (the Integrations section of the agent's Tools page). The agent reaches its apps through one built-in MCP server, `brainbase-apps`. App slugs look like `gmail` or `google_drive`.

| Command | What it does | Flags |
| --- | --- | --- |
| `agent app search <query...>` | Searches the Pipedream catalog, not the agent, so it needs no agent. `--json` prints `{apps}`. | none |
| `agent app list` | Each app with its connected accounts, never their credentials, and a warning when the agent's runtime cannot use apps yet. `--json` prints `{items, can_manage, tools_available}`. | none |
| `agent app connect <app>` | Adds the app and connects its account. An app that needs no account is added at once. One that needs an account gets a single-use link to Pipedream's sign-in on the web app, and the command waits until it is connected. `--json` prints the added app, or the link `{request_id, kind, url, expires_at}` without waiting. | `--open`/`--no-open`, `--wait`/`--no-wait` |
| `agent app remove <app>` | Destructive: disconnects the app's account, or removes an app that needs no account. Everyone using the agent loses it; running tasks on their next call. Asks first; `--yes` skips the question. | `--account <id>` (which account, when the app has several; ids are in `agent app list --json`) |
| `agent app action list <app>` | Each action with the effect that applies to it and where it comes from: its own rule, the app's rule, or none (the deployment's default, normally allow). `--json` prints `{app, app_effect, actions}`. | none |
| `agent app rule list` | Each rule's pattern, effect, and reason. `--json` prints `{items, can_manage, tools_available}`. | none |
| `agent app allow <target>` | Allow an app or one action. | `--reason <value>` (shown with the rule) |
| `agent app ask <target>` | The task stops until a person approves. | `--reason <value>` |
| `agent app deny <target>` | The action is refused. | `--reason <value>` |
| `agent app context create` | Creates a standalone integration context so a program outside Brainbase, such as one built on the Brainbase SDK, can use the agent's apps. `--json` prints the created context on one line. | `--application <value>` (required), `--max-lifetime <dur>` |
| `agent app context end <context>` | Ends the context now: its renewal handle and access grants stop working at once. Takes the `context_id` that `context create` printed. `--json` prints `{context_id, state, …}`. | `--reason <value>` (1–200 characters) |

```bash
brainbase agent app search google drive
brainbase agent app connect gmail --json
brainbase agent app action list gmail
brainbase agent app ask gmail
brainbase agent app deny gmail.gmail-send-email --reason "Drafts only"
brainbase agent app remove gmail --account <account-id> --yes
```

Rules: `<target>` is `<app>` (every action of the app that has no rule of its own) or `<app>.<action>` (one action, with the key `agent app action list` shows). A later rule on the same pattern replaces the earlier one, and the most specific rule wins. An action with no rule uses the deployment's default, normally allow.

Who can change things: `connect`, `allow`, `ask`, and `deny` are limited to the agent owner or a team admin. If the agent's runtime cannot use apps yet, `connect` says so and connects nothing. Secrets for an app account are typed on the Pipedream page, never in the terminal; treat the connect link as a credential, since anyone who opens it can connect an account to the agent until it expires.

Contexts: `--application` names the program, up to 120 characters of `a-z 0-9 . _ : / -`, starting with a letter or digit. `--max-lifetime` is when the context ends at the latest, 60s to 30d, as seconds or `<n>s|m|h|d` (default 7d). `context create` prints the renewal handle once: have the user store it in that program's secret store, and do not copy it into chat, files, or logs. It rotates on every renewal, so the program must keep the newest one. Creating a context needs your own `brainbase login` session and management rights on the agent.

## Asserting connections in CI

```bash
brainbase agent connection list --json \
  | jq -e '.integrations[] | select(.name == "slack") | .connected' \
  || { echo "Slack is not connected"; exit 1; }
```

Check the exit code before parsing: under `--json` errors go to stderr, so stdout can be empty on failure. The Connecting integrations page also warns that an unlinked folder with no agent named prints a normal-looking body with `linked: false` and no error key, so test `.linked` or the exit code rather than looking for an error.

## Names that changed since the 2026-11-03 snapshot

The 0.70.5 command list carries no aliases for these older names, and some docs prose pages still show them. Use the current ones.

| Older name | Current command |
| --- | --- |
| `agent connections` | `agent connection list` |
| `agent surface <surface>` with no action | `agent surface <surface> status` |
| `agent surface <surface> connect` | `agent connect <surface>` |
| `agent surface <surface> disconnect` | `agent disconnect <surface>` (for phone, also `agent surface phone release`) |
| `agent surface slack manifest`, `agent surface linear manifest` | `agent surface slack manifest get`, `agent surface linear manifest get` |
| `mcp list` | `agent mcp list` |
| `mcp connect <name>` | `agent mcp connect <name>`, or `agent connect <name>` |
| `integrations search` | `agent app search` |
| `integrations list` | `agent app list` (apps and accounts) and `agent app rule list` (rules) |
| `integrations add`, `integrations connect` | `agent app connect` |
| `integrations disconnect`, `integrations remove` | `agent app remove`, or `agent disconnect <app>` |
| `integrations actions <app>` | `agent app action list <app>` |
| `integrations allow\|ask\|deny` | `agent app allow\|ask\|deny` |
| `integrations context create\|end` | `agent app context create\|end` |
| `bb agent tool mcp …` (Tools primitive page) | `agent mcp …` |
