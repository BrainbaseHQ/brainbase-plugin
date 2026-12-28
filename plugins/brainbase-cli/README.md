# Brainbase CLI

Build and run agents on [Brainbase](https://brainbaselabs.com) from your terminal. This plugin teaches Claude the `brainbase` command line: every command, flag, and exit code, plus how the platform behind it works.

## What you can ask

- "Turn this folder into a Brainbase agent and push it."
- "Run a task on my triage agent, wait for it, and show me why it failed."
- "Have my digest agent run every Monday at 9 New York time."

Claude tells you before a step spends credits, and asks before it deletes, revokes, or publishes anything.

## Install

In Claude Code:

```text
/plugin marketplace add BrainbaseHQ/brainbase-plugin
/plugin install brainbase-cli@brainbase-plugin
```

## Before you start

You need a Brainbase account, Node.js 18 or later, and the CLI. Claude can run these for you, or you can:

```bash
npm install -g @brainbase-labs/cli
brainbase login
```

The plugin needs a terminal, so use it in Claude Code. In Claude chat, use the Brainbase MCP plugin instead.

## Skills

| Skill | What it covers |
| --- | --- |
| `brainbase-cli` | Installing and signing in, publishing an agent from a folder, tasks, versions, triggers, orchestrations, tokens for CI, exit codes, and errors. |
| `brainbase-platform` | How agents, harnesses, tasks, and threads fit together, and how to monitor them. |

## Network and data

The plugin is documentation only. It has no MCP server, hooks, or scripts, so on its own it reads, sends, and stores nothing. When you ask for something, Claude may run commands that reach these services with your own Brainbase sign-in:

| Service | Hosts | What goes there |
| --- | --- | --- |
| npm | `registry.npmjs.org` | Downloads the CLI, if you agree to install it. |
| Brainbase | `api.brainbaselabs.com`, `api.v1.brainbaselabs.com`, `app.brainbaselabs.com` | The commands you ask for: agents, tasks, orchestrations, and tokens. Anything you create is your workspace data, held under Brainbase's [privacy policy](https://brainbaselabs.com/privacy). Task data and traces are kept 7 days on Free, 30 days on Team, and for a custom period on Enterprise; agents and their configuration stay until you delete them. |
| Brainbase docs | `docs.brainbaselabs.com` | Page fetches when a skill checks a live docs page. No credentials. |
| Brainbase built-in MCP servers | `brainbase-*-mcp.onrender.com`, `meeting.mcp.brainbaselabs.com` | `brainbase agent pull`, `unpack`, and `sync` write these into the folder's harness configuration, so a coding agent opened there connects to them with that agent's token. |
| GitHub and other git hosts | Any host you name | `brainbase skill add <git url>` downloads the skill you point it at. |

**Linking a folder turns on tracking.** `brainbase link` and `brainbase agent pull <id> --link` route that folder's Claude Code or Codex model traffic, including your prompts and the replies, through Brainbase so the conversations show up under the agent. Add `--no-tracking` to link without it. `brainbase unlink` turns it off and restores the folder's settings.

The skills tell Claude never to ask for, print, or write a credential value.

## Support

[Open an issue](https://github.com/BrainbaseHQ/brainbase-plugin/issues). MIT license.
