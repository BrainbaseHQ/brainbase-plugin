Source: brainbase --help --json, @brainbase-labs/cli 0.70.5
Source: https://docs.brainbaselabs.com/cli/commands/benchmark; https://docs.brainbaselabs.com/cli/reference/exit-codes (`benchmark run --watch`, `benchmark run watch`)
Snapshot: 2026-12-01

# `brainbase benchmark`

## Contents

- Overview, shared flags, and ids
- What spends credits and what is destructive
- Author locally: `init`, `validate`
- Drafts: `create`, `list`, `get`, `pull`, `push`, `export`
- `import manifest|csv|bundle|hf`
- Revisions: `publish`, `revision list`
- Archive: `archive`, `restore`
- Runs: `run`, `run plan`, `run start`, `run watch`, `run list`, `run get`, `run cancel`, `run resume`, `run retry`
- Results: `result get`, `result export`, `diagnosis list`, `attempt get`, `attempt stop`, `artifact list`
- Baselines and trends: `baseline get|clear|set`, `history get`
- A full loop

## Overview, shared flags, and ids

Benchmarks: write test cases for an agent, run them, and compare the results. What a benchmark, case, check, variant, and baseline are, and the beta status of the feature: `brainbase-benchmarks`. This file is command syntax only.

A benchmark belongs to one agent. It has a draft (with a draft version number) and numbered, published revisions; runs use a revision. A run has targets (one per variant or agent version), each case is tried in one or more trials, and each try is an attempt.

| Shared flag | On | Meaning |
| --- | --- | --- |
| `--agent`, `-a <id\|name>` | every command except `init` and `validate` | The agent (default: `BB_AGENT`, the linked folder, `brainbase agent use`, else a picker). |
| `--jsonl` | every command | Print JSON lines on stdout: an event per row, page, or update (errors as JSON on stderr). |
| `--idempotency-key <key>` | `create`, `import`, `publish`, `run`, `run plan`, `run retry`, `attempt stop` | Replay a write whose answer was lost, without doing it twice (8-200 characters). |
| `--expected-version <n>` | `publish`, `push`, `archive`, `restore` (optional since 0.71.0, except `push` from something other than a pulled folder) | The draft lock to require. Defaults to the pulled folder's lock for `push`, or the current draft lock for the others. Supply the number you read with `brainbase benchmark get` when a stale draft must be refused. |
| `--limit <n>`, `--cursor <cursor>`, `--all` | list commands | A page holds `--limit` rows (1-200); `--cursor` continues from the cursor a previous page printed; `--all` reads every page. |

The global flags `--json`, `--yes` (`-y`), `--help` (`-h`), and `--no-color` apply too. Ids come from the list commands: benchmark ids from `benchmark list`, revision ids from `benchmark revision list`, run ids from `benchmark run list`, attempt ids from `benchmark diagnosis list`, target ids from `benchmark result get --json`, and plan ids from `benchmark run plan`.

## What spends credits and what is destructive

- Spends credits: `benchmark run`, `benchmark run start`, `benchmark run resume`, and `benchmark run retry` start trials, each of which runs the agent. `benchmark run plan` prints the trials it would run and their cost bound without starting anything, so plan first when the cost matters.
- Marked destructive by the CLI: `benchmark archive`, `benchmark restore`, `benchmark run cancel`, and `benchmark attempt stop`.
- Ask first without being marked: `benchmark run`, `run start`, and `run resume` (`--yes` starts without asking).
- Overwrites local files: `export --force` and `result export --force`.

## Author locally: `init`, `validate`

```bash
brainbase benchmark init refund-desk --name "Refund desk" --case-key smoke
brainbase benchmark validate refund-desk
brainbase benchmark validate - < benchmark.yaml
```

| Command | Arguments and flags | Notes |
| --- | --- | --- |
| `benchmark init [directory]` | `directory`: folder to create (default `benchmark`). `--name <name>` (default: the folder name); `--case-key <key>` the example case's key (default: from the name). | Writes `benchmark.yaml` and one example case into a new folder, offline. |
| `benchmark validate [path]` | `path`: benchmark folder or manifest file, or `-` for stdin (default: this folder). | Checks it the way the server will, offline, without uploading. `--json` prints the normalized manifest. |

## Drafts

```bash
brainbase benchmark create refund-desk
brainbase benchmark list --agent "Refund desk" --archived
brainbase benchmark get <benchmark-id> --json
brainbase benchmark pull <benchmark-id> --output refund-desk
brainbase benchmark push <benchmark-id> refund-desk --expected-version 3
brainbase benchmark export <benchmark-id> --format bundle -o refund-desk.tar.gz
```

| Command | Arguments and flags | Notes |
| --- | --- | --- |
| `benchmark create [path]` | `path`: folder, manifest file, or `-` (default: this folder). `--idempotency-key`. | Uploads the manifest as a new, unpublished draft. A benchmark with bundled files is imported instead (`benchmark import bundle`), since a draft cannot carry them. Publish the draft to run it. |
| `benchmark list` | `--archived` show archived benchmarks instead; `--limit`; `--cursor`; `--all`. | Each benchmark with its name, id, draft version, description, and when it last changed. Archived ones are hidden. |
| `benchmark get <benchmark>` | none beyond the shared ones. | Name, draft version, description, case count, and when it changed. `--json` includes the draft manifest. |
| `benchmark pull <benchmark>` | `--output`, `-o <path>` folder to write (default `benchmark-<id>`); `--revision <revision-id>` a published revision instead of the draft. | Downloads it as an authoring folder, bundled files included. Refuses a folder that already has files in it. |
| `benchmark push <benchmark> [path]` | `--expected-version <n>`, required unless the folder came from `benchmark pull`. | Replaces the draft with a local folder or manifest. Bundled files cannot change: import the edited bundle as a new benchmark instead. |
| `benchmark export <benchmark>` | `--format <yaml\|json\|bundle>` (default `yaml`); `--output`, `-o <path>` (default: the name the server gives); `--revision <revision-id>`; `--force` replace a file that is already there. | Saves the draft (or a published revision) as YAML, JSON, or a `.tar.gz` bundle with its files. An existing file is kept unless `--force`. |

## `import`

`brainbase benchmark import <kind> [source]` creates a benchmark and publishes its first revision.

| `<kind>` | Source | Uses |
| --- | --- | --- |
| `manifest <path\|->` | A manifest without bundled files (YAML or JSON). | — |
| `csv <path\|->` | One case per row. | `--mapping` turns columns into cases; `--metadata` names it. |
| `bundle <path\|->` | An authoring folder, or a `.tar.gz`, `.tar`, or `.zip` of one, bundled files included. | — |
| `hf` | A Hugging Face dataset (no source argument). | `--dataset`, `--config`, `--split`, `--mapping`, and `--metadata`. |

| Flag | Applies to | Description |
| --- | --- | --- |
| `--mapping <json\|@file\|->` | csv, hf | How columns become cases: JSON or YAML inline, `@file`, or `-` for stdin. |
| `--metadata <json\|@file\|->` | csv, hf | Name, description, and tags. |
| `--environment <json\|@file\|->` | csv, hf | The cases' environment. |
| `--evaluators <json\|@file\|->` | csv, hf | Evaluators, as a list. |
| `--primary-evaluator <key>` | csv, hf | The evaluator that scores a case. |
| `--dataset <name>` | hf | Dataset, as `owner/name`. |
| `--config <name>` | hf | Dataset config. |
| `--split <name>` | hf | Dataset split. |
| `--dataset-revision <ref>` | hf | Dataset revision (default `main`). |
| `--offset <n>` | hf | First row (default 0). |
| `--limit <n>` | hf | Rows to import, 1-10000 (default 100). |
| `--preview` | hf | Show what would be imported, without importing it. |
| `--idempotency-key <key>` | all | Replay a lost write. |

Only one input may read stdin.

```bash
brainbase benchmark import bundle refund-desk
brainbase benchmark import manifest benchmark.yaml --json
brainbase benchmark import csv cases.csv --mapping @mapping.json --metadata '{"name":"Refunds"}'
brainbase benchmark import hf --dataset owner/dataset --config default --split test --mapping @mapping.yaml --metadata @metadata.yaml --preview
```

## Revisions

```bash
brainbase benchmark publish <benchmark-id> --expected-version 3
brainbase benchmark revision list <benchmark-id> --all --json
```

| Command | Flags | Notes |
| --- | --- | --- |
| `benchmark publish <benchmark>` | `--expected-version <n>`; `--name <name>` for a new revision (at most 80 characters); `--idempotency-key`. | Freezes the draft for runs. Reuses an existing revision when its contents already exist, and never renames one. |
| `benchmark revision list <benchmark>` | `--limit <n>` (1-200, default 50); `--before-revision <n>` only revisions numbered below this; `--all`. | Published revisions, newest first. Runs take a revision id from here. |

## Archive

| Command | Flags | Notes |
| --- | --- | --- |
| `benchmark archive <benchmark>` | `--expected-version <n>`. | Destructive. Hides it from `benchmark list` and stops new runs; its runs and results are kept. Asks first (`--yes` skips). |
| `benchmark restore <benchmark>` | `--expected-version <n>`. | Marked destructive. Lists it again and allows new runs. Asks first (`--yes` skips). |

## Runs

```bash
brainbase benchmark run <benchmark-id> --yes
brainbase benchmark run <benchmark-id> --agent-version 21 --agent-version current --yes
brainbase benchmark run <benchmark-id> --variant fast=<model-id> --variant default --repetitions 3 --watch --yes
brainbase benchmark run plan <benchmark-id> --revision <revision-id> --variant default=<model-id>
brainbase benchmark run start <plan-id> --yes
brainbase benchmark run watch <run-id> --jsonl
brainbase benchmark run list <benchmark-id> --status running
brainbase benchmark run cancel <run-id> --yes
```

`brainbase benchmark run <benchmark>` plans a run of the latest published revision (or `--revision`) and starts it. It asks first; `--yes` starts it without asking. To review the plan and its cost bound before starting, use `run plan` and then `run start`.

Flags shared by `benchmark run` and `benchmark run plan`:

| Flag | Description |
| --- | --- |
| `--revision <revision-id>` | Revision to run. Default: the latest published. |
| `--variant <key\|key=model\|json>` | A target to run: a key, `key=model`, or a JSON object. Repeatable. Default: one target, `default`. |
| `--agent-version <number\|version-id\|current>` | One version row per flag, in order; `current` captures edits. Repeatable. Cannot be combined with `--variant`. |
| `--case <case-key>` | Only this case. Repeatable. Default: every case. |
| `--repetitions <n>` | Runs of each case per target, 1-10 (default 1). |
| `--concurrency <n>` | Trials at once, 1-50 (default 5). |
| `--label <label>` | A name for the run. |
| `--change-note <note>` | What changed since the last run. |
| `--comparison-origin-target <target-id>` | Compare against this earlier target. |
| `--runtime-release <release-id>` | Pin the sandbox runtime release. |
| `--idempotency-key <key>` | Replay a lost write. On `run plan`, planning twice with the same key returns the same plan. |

Only on `benchmark run`: `--watch` follows the run until it finishes or pauses, and `--interval-ms <n>` sets how often to check (100-60000, default 2000).

| Command | Arguments and flags | Notes |
| --- | --- | --- |
| `benchmark run plan <benchmark>` | The shared run flags. | Prints the trials it would run and their cost bound, without starting. A plan expires. |
| `benchmark run start <plan>` | `plan`: the plan id. | Starts the run a plan describes. Asks first; `--yes` starts it without asking. |
| `benchmark run watch <run>` | `--interval-ms <n>` (100-60000, default 2000). | Follows a run until it finishes: progress on stderr, the final run on stdout (`--jsonl`: a line per change). |
| `benchmark run list [benchmark]` | `--status <status>` (`queued`, `running`, `paused`, `cancelling`, `cancelled`, `succeeded`, `failed`); `--revision <revision-id>`; `--agent-version <number\|version-id>`; `--state <running\|finished\|stopped>`; `--q <text>` search labels, notes, or an exact run number, literally; `--limit`; `--cursor`; `--all`. | The agent's runs, newest first, with label, status, and trial counts. The filters intersect. |
| `benchmark run get <run>` | none beyond the shared ones. | Status, trial counts (done, passed, failed, and cancelled), how many trials run at once, its change note and, when paused, why. |
| `benchmark run cancel <run>` | none beyond the shared ones. | Destructive. Asks first, then requests cancellation; the run may take a moment to stop. Check it with `run get`. |
| `benchmark run resume <run>` | none beyond the shared ones. | Asks first, then lets a paused run (out of credits, for one) carry on. |
| `benchmark run retry <run>` | `--trial <trial-id>` required, repeatable; `--idempotency-key`. | Retries only the selected failed trials, by trial UUID. A paused run queues them until an explicit resume. Reuse the key and the exact selection if the response is uncertain. |

Watching (`run --watch` or `run watch`) exits 1 when the run fails, is cancelled, or pauses (with how to resume it). Ctrl-C stops watching, not the run, and exits 130.

## Results

```bash
brainbase benchmark result get <run-id> --json
brainbase benchmark result export <run-id> -o results.zip
brainbase benchmark diagnosis list <run-id> --all --jsonl
brainbase benchmark attempt get <run-id> <attempt-id>
brainbase benchmark artifact list <run-id> <attempt-id>
```

| Command | Arguments and flags | Notes |
| --- | --- | --- |
| `benchmark result get <run>` | `--baseline-target <target-id>` compare against this target. | Each target with trials passed and failed, its pass rate, and its score. `--json` has every case and evaluator. |
| `benchmark result export <run>` | `--output`, `-o <path>` (default: the name the server gives); `--force`; `--include-billing-receipts` what each trial was charged. | Saves every case, attempt, and evaluator result as a zip. An existing file is kept unless `--force`. |
| `benchmark diagnosis list <run>` | `--limit <n>` (1-200); `--cursor`; `--all`. | One row per case and repetition: its outcome, score, and a summary of why. The attempt id opens the details. |
| `benchmark attempt get <run> <attempt>` | `--evaluator-limit <n>` (1-200); `--evaluator-cursor <cursor>`; `--artifact-limit <n>` (1-200); `--artifact-cursor <cursor>`. | One attempt of a case: its status, phase, and failure, the evaluator results, and the artifacts it kept. |
| `benchmark attempt stop <run> <attempt>` | `--idempotency-key`. | Destructive. Stops only this attempt. An already terminal attempt prints its state without error. |
| `benchmark artifact list <run> <attempt>` | `--limit <n>` (1-200, default 50); `--cursor`; `--all`. | The artifacts an attempt kept: final output, trajectory, logs, and the files evaluators kept, with kind, size, and type. |

## Baselines and trends

```bash
brainbase benchmark baseline get <benchmark-id>
brainbase benchmark baseline set <benchmark-id> default <target-id>
brainbase benchmark baseline clear <benchmark-id> default
brainbase benchmark history get <benchmark-id>
```

| Command | Arguments and flags | Notes |
| --- | --- | --- |
| `benchmark baseline get <benchmark>` | `--limit <n>` runs of history per target (1-50). | The run each target is compared against, with its latest score. |
| `benchmark baseline set <benchmark> <target-key> <target-id>` | `target-key` such as `default`; `target-id`: a target of a finished run, from `benchmark result get --json`. | Makes that target the baseline for the key from now on. |
| `benchmark baseline clear <benchmark> <target-key>` | none beyond the shared ones. | Removes the baseline for the key; its runs are kept. |
| `benchmark history get <benchmark>` | `--limit <n>` runs of history per target (1-50). | Each target's latest score, the change since the run before, and its baseline. `--json` has the whole trend. |

## A full loop

```bash
brainbase benchmark init refund-desk --name "Refund desk"
# edit refund-desk/benchmark.yaml and its cases
brainbase benchmark validate refund-desk
brainbase benchmark create refund-desk --json                 # note the benchmark id
brainbase benchmark get <benchmark-id>                        # note the draft version
brainbase benchmark publish <benchmark-id> --expected-version <n>
brainbase benchmark revision list <benchmark-id>              # note the revision id
brainbase benchmark run plan <benchmark-id> --revision <revision-id>   # read the cost bound
brainbase benchmark run start <plan-id> --yes
brainbase benchmark run watch <run-id>
brainbase benchmark result get <run-id>
```

The sources do not give the `benchmark.yaml` schema or the mapping format for `import csv|hf`; scaffold with `benchmark init`, check with `benchmark validate`, and open `brainbase-benchmarks` or the live docs for the fields.
