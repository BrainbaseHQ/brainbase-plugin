Source: brainbase --help --json, @brainbase-labs/cli 0.70.5
Source: https://docs.brainbaselabs.com/cli/commands/template; https://docs.brainbaselabs.com/cli/concepts/templates; https://docs.brainbaselabs.com/cli/commands/skill; https://docs.brainbaselabs.com/cli/concepts/skills; https://docs.brainbaselabs.com/cli/commands/mcp
Source: https://docs.brainbaselabs.com/cli/reference/files (`.brainbase.json`); https://docs.brainbaselabs.com/cli/reference/exit-codes (remove and update semantics)
Snapshot: 2026-12-01

# Registry and catalog commands: `brainbase template`, `brainbase skill`, `brainbase mcp`

## Contents

- Templates: concept and components
- `template pack|publish|search|info|onboard|list|remove`
- Skills: sources and the registry
- `skill add|list|update|remove|search|info|publish`
- Top-level `mcp add|check`
- Provenance: `.brainbase.json`
- Exit-code notes

Registry operations use the registry host (`https://api.v1.brainbaselabs.com`, override `BRAINBASE_REGISTRY_URL`), not the `/v2/cli` control plane. `template` and `skill` need a credential. What a skill is on Brainbase, and the manifest `skills:` list, is covered in depth by `brainbase-skills`.

Destructive (marked so by the CLI): `template remove` and `skill remove`. `skill add` asks before overwriting a skill that already exists. Nothing in this file spends credits.

## Templates: concept and components

A template is a versioned, installable bundle of agent components. `template pack` captures a working agent; `template onboard` installs it elsewhere. Components land where the harness already reads them (see `references/harnesses-and-sync.md`); templates target any supported harness, including `kafka`.

| Component | What it is |
| --- | --- |
| Skill | A SKILL.md folder the harness loads on demand. |
| MCP server | A Model Context Protocol server config (URL or stdio command). |
| Command | A slash command / prompt the harness exposes. |
| Sub-agent | A scoped agent definition (Claude Code / Kafka). |
| Playbook | A markdown playbook plus an auto-managed table in the instructions file. |
| Instruction | A block injected into CLAUDE.md / AGENTS.md / KAFKA.md between markers. |
| File | An arbitrary file or directory copied to a target path. |

Templates are addressed as `creator/slug` and resolve to the latest published version unless pinned (`creator/slug@version`). Installs are tracked per machine in `~/.brainbase/installed.json`; packed templates live in `~/.brainbase/registry/<creator>/<slug>/<version>/`. Use the agent manifest to manage one live agent; use templates to package a reusable starting point. `brainbase agent create --template creator/slug[@version]` starts a new cloud agent from a registry template (`references/commands-agent.md`).

## `template` commands

```bash
brainbase template pack                          # needs a terminal; asks what to include
brainbase template publish acme/support@1.2.0 --visibility unlisted --yes
brainbase template search support
brainbase template search --target codex --json
brainbase template info acme/support@1.2.0 --json
brainbase template onboard acme/support@1.2.0 --harness codex --yes
brainbase template list --all --json
brainbase template remove acme/support --yes
```

| Command | Arguments and flags | Notes |
| --- | --- | --- |
| `template pack` | none | Bundles the agent in this folder into a template on this machine. Asks which skills, MCP servers, and files to include, and the name, version, and description. Needs a terminal. |
| `template publish [ref]` | `ref`: `creator/slug[@version]` (asked for when left out). `--visibility <public\|unlisted\|private>`. | Uploads a packed template to the registry. `--json`: `{"ref"}`. |
| `template search [query]` | `--category <value>`; `--target <harness>`; `--page <n>` (from 1). | Without a query it matches everything. `--json`: the registry's page of results (`{"results", "total", …}`). |
| `template info <ref>` | `ref`: `creator/slug[@version]`. | `--json`: `{"package", "version"}`. |
| `template onboard <ref>` | `ref`: `creator/slug[@version]`, or a packed template's name. `--harness <id>` (default: detected); `--scope <global\|project>`. | Installs or refreshes a template here: writes its skills, MCP servers, instructions, and files into the harness layout. `--json`: `{"ref", "installed"}`. |
| `template list` | `--all` include templates installed in other folders. | Templates installed for this folder and globally, and the ones packed on this machine. `--json`: `{"installed", "local"}`. |
| `template remove <name>` | `name`: `creator/slug`. | Destructive. Removes the files it installed here. Asks first; `--yes` skips the question. `--json`: `{"name", "removed"}`. |

`template publish` can partly succeed: the template publishes but a skill inside it does not reach the registry and stays inline. The skills that shipped inline are named and the run closes on `PUBLISHED (PARTIAL)` with exit 1.

## Skills: sources and the registry

A skill is a `SKILL.md` folder the harness loads on demand. `skill add` records where each came from so `skill list` and `skill update` know its origin.

| Source form | Fetched from |
| --- | --- |
| `owner/repo` | GitHub short-form (not the registry). |
| `owner/repo@ref` | GitHub at a branch or tag. |
| `github:owner/repo/sub/path[@ref]` | GitHub with a subpath. |
| `https://github.com/owner/repo/tree/REF/sub` | GitHub tree URL. |
| `https://gitlab.com/...`, `git@host:...`, `git+<url>` | Generic git (there is no `git:` scheme). |
| `brainbase://creator/slug@version` | Brainbase skill registry. |

A bare `creator/slug` is GitHub, never the registry: use `brainbase://creator/slug@version` to install from the registry. Pin a version inside the source string, not with a flag. `search`, `info`, and `publish` address registry skills as `creator/slug`.

These commands install skills into this machine's harness folders. To install a registry skill on the cloud agent itself, use `brainbase agent skill install|list|uninstall` (`references/commands-agent.md`). Inside an agent manifest, `skills:` uses a different grammar (`registry:creator/slug@1.4.0`, `registry:slug`, `./path`) resolved at `agent pull` time; version ranges such as `@^2.0` are rejected by every command that reads the manifest. See `references/agent-manifest.md`.

## `skill` commands

```bash
brainbase skill add anthropics/skills/pdf
brainbase skill add brainbase://acme/triage@1.0.0 --harness codex --yes
brainbase skill list --json
brainbase skill update pdf --harness codex --yes
brainbase skill remove pdf --harness claude-code --scope project --yes
brainbase skill search --agent codex --json
brainbase skill info acme/triage --json
brainbase skill publish ./triage --name acme/triage --skill-version 1.0.0 --yes
```

| Command | Arguments and flags | Notes |
| --- | --- | --- |
| `skill add <source>` | `--as <slug>` local name (default: the subpath or repo name); `--harness <id>` (default: detected); `--scope <global\|project>`. | Installs from GitHub, a git URL, or the registry. Asks before overwriting a skill that already exists; `--yes` skips the question. `--json`: `{"source", "slug"}`. |
| `skill list` | none | Installed skills and where they came from, across every harness and scope this CLI installs to. `--json`: one entry per skill (`{"slug", "harness", "scope", "dir", "source", "has_skill_md"}`). |
| `skill update <slug>` | `--harness <id>`; `--scope <global\|project>`. | Fetches the skill again from the source it was installed from. `--json`: `{"slug", "updated"}`. |
| `skill remove <slug>` | `--harness <id>`; `--scope <global\|project>`. | Destructive. Asks first, and which copy when several harnesses have it; `--yes` skips the question. `--json`: `{"slug", "removed"}`. |
| `skill search [query]` | `--category <value>`; `--agent <harness>` only skills for this harness; `--page <n>` (from 1). | `--json`: the registry's page of results (`{"results", "total", "page", …}`). |
| `skill info <ref>` | `ref`: `creator/slug`. | `--json`: the registry entry and its latest version. |
| `skill publish [dir]` | `dir` defaults to this folder. `--name <creator/slug>`; `--skill-version <x.y.z>`; `--visibility <public\|unlisted\|private>`; `--harness <id>` the harness it is tagged for. | Publishes a folder with a `SKILL.md`. Asks for the `creator/slug` and version unless `--name` and `--skill-version` are given; both are required with `--yes`. `--json`: `{"dir", "name", "version"}`. |

Note that `skill search --agent` takes a harness, not an agent id; everywhere else in the CLI `--agent` names an agent.

## Top-level `mcp add|check`

The top-level `mcp` group checks MCP servers and adds one from the catalog to the local manifest. The agent's own servers and their sign-in are `brainbase agent mcp add|connect|disable|enable|list|remove|search` (`references/commands-connections.md`). `brainbase mcp list` and `brainbase mcp connect` are not commands or aliases in 0.70.5: use `brainbase agent mcp list` and `brainbase agent mcp connect <name>`.

```bash
brainbase mcp add io.github.example/linear --name issues --yes
brainbase mcp check --json
```

| Command | Arguments and flags | Notes |
| --- | --- | --- |
| `mcp add <registry-name>` | `registry-name`: the exact catalog name, for example `io.github.example/linear` (find one with `brainbase agent mcp search`). `--name <local-name>` its name in the manifest (default: the last part of the catalog name); `--agent <id>` refuse unless this folder's manifest belongs to this agent. | Writes the server's remote URL into `brainbase.agent.yaml`; `brainbase agent push` sends it. Asks first at a terminal; `--yes` skips the question. `--json`: `{"kind", "name", "url", "file", "requires_auth"}`. |
| `mcp check` | none | Probes every enabled remote server in the harness config this folder has (written by `brainbase agent pull`), through the Brainbase proxy. Sandboxes run it at boot. `--json`: `{"check_status", "servers"}`. |

`mcp check` exits 0 whenever the check ran, even when servers are unhealthy, and 1 only when it could not run; read `check_status` and the per-server entries. `BRAINBASE_MCP_CHECK_TIMEOUT_MS` sets how long it waits for each server (default 8000). URLs are stripped and known credential shapes are redacted in its output; an opaque value under a name the redactor does not recognise can still appear.

To add a server to the cloud agent at once, without editing the manifest, use `brainbase agent mcp add <name>`.

## Provenance: `.brainbase.json`

`skill add`, `skill update`, and template installs stamp a `.brainbase.json` beside `SKILL.md` recording the source (GitHub, git, registry, or local path). `skill update` uses it to fetch again, `skill list` to show the source, and `template pack` to decide whether to reference the skill or inline it. A skill folder without one is treated as not installed by the CLI, so a template install never displaces it.

## Exit-code notes

- `template remove` and `skill remove` on something not installed print that they found no installation and exit `0` (removing an absent thing is the state you asked for), so teardown scripts can remove unconditionally.
- `skill update <slug>` on a skill that is not installed prints the same sentence, `No skill named <slug> found.`, but exits `1`. Branch on the exit code, not the text.
- `skill publish --name acme/thing --skill-version 1.2.0 --yes` exits non-zero on failure; test `if ! brainbase skill publish …; then …; fi`.
