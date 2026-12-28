# Brainbase Skills

Fifteen skills that teach your coding agent how the [Brainbase](https://brainbaselabs.com) agent platform works: the exact commands, endpoints, fields, limits, and error codes from the public docs at [docs.brainbaselabs.com](https://docs.brainbaselabs.com) and the public [changelog](https://app.brainbaselabs.com/changelog). Where the docs are silent the skill says so instead of guessing, and it tells the agent when an action spends credits or can't be undone.

This folder is the plugin: the manifests, the icon, and the skills. Install instructions for every supported tool, the eval results, and the contributor docs are in the [repository README](https://github.com/BrainbaseHQ/brainbase-plugin#readme).

## Install

In Claude Code:

```text
/plugin marketplace add BrainbaseHQ/brainbase-plugin
/plugin install brainbase@brainbase-plugin
```

For Codex, Cursor, and other tools, use the skills zip described in the repository README.

## Skills

A skill opens when the agent decides the conversation needs it, so you rarely invoke one by name. When you do, use `/brainbase:<skill>` in Claude Code or `$<skill>` in Codex.

| Skill | What it covers |
| --- | --- |
| `brainbase-platform` | Orientation: agents, harnesses, tasks and threads, the Universal Harness API, agent configuration basics (instructions, playbooks, modes, versions, secrets), monitoring tasks, and which skill to open next. |
| `brainbase-cli` | The `brainbase` CLI end to end: install, login and tokens, the agent manifest, init/create/link/pull/push/sync, tasks from the terminal, templates, skills, orchestrations, exit codes, environment variables. |
| `brainbase-mcp-tools` | Operating Brainbase through the Brainbase MCP instead of the CLI: connecting and OAuth, every tool by area, revisions, idempotency keys and confirmations, which calls spend credits, a CLI-to-MCP command map, and which areas the MCP does not reach. |
| `brainbase-llm-gateway` | Models and routing: the catalog and model IDs, defaults per harness, Auto, per-harness availability, switching a task's model, Bring Your Own Bedrock, vendor keys, harness tracking through the model proxy. |
| `brainbase-sandboxes` | Sandboxes and machines: providers, sizes and pricing, GPU, `machine_kind`, the machines API, entrypoint, file system, shared folders, file transfers, previews, Cloudflare sleep and resume. |
| `brainbase-orchestration` | Orchestrations: graphs of agents, edges, triggers and schedules, the orchestration manifest, CLI and API, templates, shared secrets, MCP servers and memory, scheduled agents, workflows. |
| `brainbase-surfaces` | Surfaces: chat, Slack, Linear, GitHub, phone and meetings; connecting them from the console and CLI; what each surface lets people do. |
| `brainbase-interfaces` | Interfaces: private dashboards an agent builds for its users; audiences, building in chat, source edits, publishing, rollback, archive, `brainbase interface`. |
| `brainbase-benchmarks` | Benchmarks (beta): cases, checks, versions, runs, variants, baselines, results, import and export, the API, harness bake-offs. |
| `brainbase-evals` | Evaluations: turn-level automatic checks, the manifest `evals` list, the evals API, agent-as-judge, eval-driven development, credits and write credentials. |
| `brainbase-permissions` | Access control: organizations, teams, projects and members; roles; PAT scopes and resource scope; API keys versus sessions; Allow/Ask/Deny rules; secrets; audiences; spend limits; SSO. |
| `brainbase-tools` | Tools: integrations through `brainbase-apps` and `bb-apps`, integrations from code, MCP servers (agent, orchestration, built-in), functions, browser. |
| `brainbase-skills` | Skills on Brainbase: installing from the registry, GitHub or git, the manifest `skills` list, `brainbase skill` commands, publishing, skills versus instructions versus playbooks. |
| `brainbase-memory` | Memory: structured tables, the `memory_*` tools, `capabilities.memory`, shared memory across an orchestration, memory versus playbooks and secrets. |
| `brainbase-payments` | Payments (beta) and money: agent purchase requests with wallet approvals, the Payments page; credits, the prepaid wallet, top-ups, spend limits, billing, what consumes credits. |

### Companion: Brainbase MCP

The same marketplace lists [`brainbase-mcp`](https://github.com/BrainbaseHQ/brainbase-mcp), the official Brainbase MCP with its operating skill. The skills here explain the platform; the MCP gives the agent live, authenticated access to your agents, evals, orchestrations and tasks. This plugin's `brainbase-mcp-tools` skill is the reference for that MCP: which tool does what, and what each area of the platform can and cannot do through it. It works with any client that has the MCP connected, including ones that cannot install the companion. Install both for the full picture:

```text
/plugin install brainbase-mcp@brainbase-plugin
```

## Network and data

The plugin is documentation only: Markdown skills and their reference files. It ships no MCP server, no hooks and no scripts that run on install or at load time, so the plugin itself reads nothing from your machine, sends nothing and stores nothing. Following a skill, your agent may run commands or requests on your behalf, with your own Brainbase credentials, to these services:

| Service | Hosts | What goes there |
| --- | --- | --- |
| Brainbase platform (the vendor of this plugin) | `api.brainbaselabs.com`, `api.v1.brainbaselabs.com`, `app.brainbaselabs.com` | API calls the skills document (agents, tasks, evals, orchestrations, machines, tokens), made with your `BRAINBASE_API_KEY` or `BRAINBASE_TOKEN`. If your client has the Brainbase MCP connected, the skills also name its tools; those calls go to `https://api.brainbaselabs.com/mcp` under the OAuth grant you gave that client through `app.brainbaselabs.com`, not under a key. Anything you create there is your workspace data, held under Brainbase's [privacy policy](https://brainbaselabs.com/privacy); how long depends on the data and your plan (task data and traces are kept 7 days on Free, 30 days on Team, custom on Enterprise; agents and their configuration stay until you delete them). |
| Brainbase docs | `docs.brainbaselabs.com` | Plain page fetches when a skill asks the agent to check a live docs page. No credentials. |
| Brainbase built-in MCP servers | `brainbase-*-mcp.onrender.com`, `meeting.mcp.brainbaselabs.com` | Reached from inside a Brainbase sandbox by the agent running there, and also from your own machine: `brainbase agent pull`, `unpack` and `sync` write the built-in entries into the local harness config (`.mcp.json` or Claude Code's user config file, `~/.codex/config.toml`, `.kafka/kafka.json`), so a harness opened in that folder connects to them with the agent's `BRAINBASE_TOKEN` and sends it tool calls (memory rows, browser actions, connector requests). The standalone-integrations workflow also has your own code call `brainbase-pipedream-mcp.onrender.com` with a short-lived access grant (`bbig_…`). |
| GitHub and other git hosts | `github.com`, `gitlab.com`, any git host you name | The release zip that the repository's install instructions download; `brainbase skill add <git url>` downloads a skill from whatever repository you point it at; `git clone` examples that use your own `GITHUB_TOKEN` for your own private repositories. |

Other third-party hosts named in the skills (`api.githubcopilot.com`, vendor documentation sites) appear only as examples of what you might configure on your own agent. The skills tell the agent never to ask for, print or write credential values, and to reference them by environment variable name instead.

## License

MIT. See [LICENSE](LICENSE).
