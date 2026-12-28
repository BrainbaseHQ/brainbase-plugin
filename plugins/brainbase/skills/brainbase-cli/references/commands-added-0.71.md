Source: brainbase --help --json, @brainbase-labs/cli 0.71.0, compared with 0.70.5
Snapshot: 2026-12-28

# What CLI 0.71.0 added since 0.70.5

## Contents

- Check the installed version first
- `agent trigger`: an agent's own schedules, webhooks, and app events
- `agent version release` and `agent version results`
- `agent improvement`
- `agent evaluation restore`
- New flags on existing commands
- Changed behavior

## Check the installed version first

Nothing here exists in 0.70.5. Run `brainbase --version`; if it is older, tell the user and let them decide whether to run `npm install -g @brainbase-labs/cli`. Every command takes the global flags and `--agent`, `-a <id|name>`, and picks its agent the way other `agent` commands do.

## `agent trigger`: an agent's own schedules, webhooks, and app events

A trigger the agent owns starts one task per fire. The task's first message is the prompt (`-m`) followed by the event. An orchestration's triggers are separate: `orchestration trigger …` and `orchestration schedule …`.

| Command | What it does |
| --- | --- |
| `agent trigger list` | Each trigger with what starts it, its state or why it is paused, its prompt, and how often it fired. |
| `agent trigger add schedule "<cron>"` | 5-field cron, read in `--timezone <zone>` (default UTC). `--at <time>` runs once instead (ISO 8601 with an offset). |
| `agent trigger add webhook` | Makes a URL that starts the agent. Only members can fire it unless `--public`. |
| `agent trigger add app <key>` | Listens for an event in a connected app. Find the key with `orchestration trigger catalog list`. Flags: `--prop name=value` (repeat), `--account <id>`, `--filter "<field> contains <text>"` or `"<field> equals <text>"` (repeat; all must hold), `--provider <pipedream\|composio>`, `--test-mode`. |
| `agent trigger get <trigger>` | Settings and prompt. `--url` also prints a webhook's URL. |
| `agent trigger set <trigger>` | Changes only the flags given, and does not ask first: `--on`, `--off`, `--test-mode`, `-m`, `--cron`, `--at`, `--timezone`, `--public`, `--no-public`, `--prop` (replaces every prop), `--filter` (replaces the filter), `--clear-filter`. |
| `agent trigger test <trigger>` | Fires it now, on or off. `--event <json\|file\|->` supplies the event. Asks first. |
| `agent trigger fire <trigger>` | Fires a webhook trigger with your login. `--data <json\|file\|->`, `--idempotency-key <key>`. A trigger that is off records the fire, starts nothing, and exits 1. |
| `agent trigger run list <trigger>` | The last 20 fires, whether each started the agent, and any error. |
| `agent trigger remove <trigger>` | Destructive. Asks first. |

```bash
brainbase agent trigger add schedule "0 9 * * 1" --timezone America/New_York -m "Write the weekly digest"
brainbase agent trigger add webhook -m "Handle the event below"
brainbase agent trigger add app gmail-new-email-received -m "Triage it" --test-mode
brainbase agent trigger add app google_calendar-upcoming-event-alert --filter "meeting.title contains board" -m "Prepare a brief"
```

- Each fire that starts a task spends credits, and so do `trigger test` and `trigger fire`. A new trigger is on unless `--off` or `--test-mode` is given, so confirm with the user before adding one.
- `--public` lets anyone holding the URL start the agent. Confirm before opening it.
- A webhook URL is a secret. Do not print it with `--url` unless the user asked for it.
- An app event that fails the filter is recorded and starts nothing.

## `agent version release` and `agent version results`

| Command | What it does |
| --- | --- |
| `agent version results [version]` | One row per benchmark with the stored result and latest finished run. Defaults to the newest saved version. `--benchmark <id>`. |
| `agent version release approve <version>` | Records a decision to release. `--reason` is required; `--accept <case>` and `--block <case>` settle known failures (default: accept); `--rollback <version>`. |
| `agent version release reject <version>` | Records a decision not to release. Same flags. |
| `agent version release list [version]` | Decisions, newest first. `--limit` 1-200 (default 50), `--cursor`. |
| `agent version release show <decision>` | One decision with its reason, per-failure choices, rollback, and evidence. |

Approving only records the decision. It never pins, restores, or deploys: run `agent version pin <version>` separately. `approve` and `reject` are destructive commands and ask first. The reason must come from the user; do not write one for them.

## `agent improvement`

| Command | What it does |
| --- | --- |
| `agent improvement list` | Newest first, one page. `--limit` 1-200 (default 50), `--cursor`. |
| `agent improvement show <improvement>` | The problem, evidence, change, and proof. |
| `agent improvement create --data <json\|file\|->` | Destructive. Body fields: `title`, `problem`, `evidence`, `change_version_id`, `section_summary`, `test_case`, `comparison`, `release_decision_id`, `change_record_url`. |
| `agent improvement update <improvement> --data <json\|file\|->` | Destructive. Omitted fields stay as they are; null clears only the proof and link fields that allow it. |

## `agent evaluation restore`

`agent evaluation restore <evaluation>` brings back an archived evaluation with its version history and past results. On an active one it changes nothing.

## New flags on existing commands

| Command | New flag |
| --- | --- |
| `agent create`, `agent update` | `--auto-shutdown <minutes\|never\|default>`: idle sandbox shutdown, 1-10080 minutes, or forms such as `30m`, `1h`, `7d`. The default is 10 minutes. `never` keeps the sandbox alive, and a live sandbox bills, so confirm first. |
| `agent app action list`, `agent app connect`, `agent app list`, `agent app remove`, `agent app search`, `agent connect`, `agent disconnect` | `--provider <pipedream\|composio>`: default `pipedream`; `agent app list` shows all providers by default. |
| `orchestration trigger add` | `--provider`, `--filter`. |
| `orchestration trigger set` | `--filter`, `--clear-filter`. |
| `orchestration trigger catalog list`, `orchestration trigger catalog get` | `--provider`. |
| `benchmark publish` | `--name <name>` for a new revision. |

## Changed behavior

- `agent evaluation delete` now archives. In 0.70.5 it deletes past results for good, and there is no `restore`, so check `brainbase --version` and tell the user which will happen before running it.
- `agent evaluation update` is now marked destructive, so without a terminal it needs `--yes`.
- `benchmark publish`, `archive`, and `restore` no longer require `--expected-version`. `push` requires it only when the folder did not come from `benchmark pull`.
- `benchmark run plan` no longer requires `--revision`; it uses the latest published revision.
- `agent create --runtime` no longer offers `kafka_cloud` and recommends `pi` for new agents.
- Benchmark output now says "task" where it said "case". The flag is still `--case`.
