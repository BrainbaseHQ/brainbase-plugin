# Brainbase MCP

Build, test, deploy, and monitor agents on [Brainbase](https://brainbaselabs.com) from Claude, with no terminal. This plugin connects Claude to your Brainbase account through the official Brainbase MCP, and adds a skill that explains how to use its tools safely.

## What you can ask

- "Create a support triage agent on Brainbase and run a test task on it."
- "Which of my agents failed a task this week, and why?"
- "Add an eval that checks replies are polite, then show me the results."

Claude tells you before a step spends credits, and asks before it deletes, publishes, or widens access to anything.

## Install

In Claude Code:

```text
/plugin marketplace add BrainbaseHQ/brainbase-plugin
/plugin install brainbase-mcp@brainbase-plugin
```

## Before you start

You need a Brainbase account. Sign in once before you ask for anything, because Claude has no Brainbase tools until you do:

1. In Claude Code, run `/mcp`.
2. Choose the `brainbase` server, then authenticate.
3. Sign in to Brainbase in the browser window that opens, and approve access.

You never paste an API key. If the tools still don't appear, restart Claude Code.

Access covers everything you can already reach on Brainbase, not one agent. You can disconnect it at any time from your client's MCP settings.

## Skill

`brainbase-mcp-tools` covers every tool by area, which calls spend credits, how to avoid overwriting someone else's change, and what to do when the MCP has no tool for a step.

## Network and data

The plugin has no hooks or scripts. It connects to these services:

| Service | Hosts | What goes there |
| --- | --- | --- |
| Brainbase MCP | `api.brainbaselabs.com/mcp` | The tool calls Claude makes for you: agents, tasks, evals, orchestrations, and their settings. Anything you create is your workspace data, held under Brainbase's [privacy policy](https://brainbaselabs.com/privacy). Task data and traces are kept 7 days on Free, 30 days on Team, and for a custom period on Enterprise; agents and their configuration stay until you delete them. |
| Brainbase sign-in | `app.brainbaselabs.com` | The OAuth sign-in that approves access. |
| Brainbase docs | `docs.brainbaselabs.com` | Page fetches when the skill checks a live docs page. No credentials. |

Secret values never go through the MCP. When a step needs one, Claude gives you a link to enter it on Brainbase.

## Support

[Open an issue](https://github.com/BrainbaseHQ/brainbase-plugin/issues). MIT license.
