# Changelog

## Unreleased

### Changed

- Directory review fix: examples no longer read a credential from a shell variable. Request examples show `YOUR_BRAINBASE_API_KEY`, `YOUR_BRAINBASE_TOKEN`, and `YOUR_BRAINBASE_SESSION_TOKEN` in place of `$BRAINBASE_API_KEY`, `$BRAINBASE_TOKEN`, `$BRAINBASE_SESSION_TOKEN`, and `$BRAINBASE_RENEWAL_HANDLE`; the bake-off script and the integrations client sample use the same kind of placeholder; manifest secret references are written as `${NAME}`; and the built-in MCP notes describe the token header in words. The baseline example's `$TARGET_KEY` is renamed `$BASELINE_TARGET`. Version 0.3.1.
- Directory review fix, second pass, from the portal's own validation of the branch: the CI examples say the CI system sets `BRAINBASE_TOKEN` instead of exporting it from another variable; secret-name examples read `process.env.NAME`; the private-repository entrypoint example is described in prose; the Slack examples show a placeholder where a secret manager command stood; the global Claude Code config file is named in words; and "supply" replaces a verb the check reads as a password-manager command.
- `brainbase-mcp-tools` is rewritten against the Brainbase MCP's own tool list as of 2026-12-01. The inventory now covers teams, members, models, billing, secrets, apps and their rules, surfaces, benchmarks, webhook and app triggers, decision nodes, shared orchestration resources, task update and delete, task trees and the Board, files, machines, interfaces, and designs, along with the hand-off tools (`connect_requests_create`, `console_links_get`) for sign-ins and secret values. The safety rules, the coverage matrix, and the CLI-to-MCP map are rebuilt to match, and every other skill's "Brainbase MCP coverage" line is corrected: no area is in the "none" state any more.
- `brainbase-cli` is rewritten against CLI 0.70.5 (`brainbase --help --json`): the `brainbase <resource> [<sub-resource>…] <verb>` command names, the `bb` short name, and the `benchmark`, `board`, `decide`, `telemetry`, `ui`, `model`, `task files`, and orchestration sub-resource commands. The other skills use the current command names.
- The grounding rule admits two more sources for names and parameters: the tool list the Brainbase MCP returns to a signed-in client, and the CLI's own command list. Version 0.3.0.
- Three eval cases that expected "no MCP tool" now expect the tools and are renamed: `mcp-handoff-from-shell-less-client`, `sandbox-machines-through-mcp`, and `interface-publish-through-mcp`. The changed cases have not been re-run.
- The grounding rule admits the official `BrainbaseHQ/brainbase-mcp` package as a source for Brainbase MCP tool names, cited with its version. `brainbase-tools` hands its Brainbase MCP content to `brainbase-mcp-tools`; `brainbase-platform`, `brainbase-evals` and `brainbase-skills` drop claims the package contradicts (that the MCP exposes the same operations as the CLI, that no eval or skill tools are named, and a tool count the sources disagree on).
- README gains a "Network and data" section listing every service the skills can direct an agent to and what the plugin itself does and does not do.
- Marketplace review fixes: the private-repo clone example in `brainbase-sandboxes` sends the token in a `git -c http.extraHeader` header instead of embedding it in the URL; the orchestration MCP host override is described with a plain `<thread_id>` placeholder; the plugin's display name is "Brainbase Skills" to keep it apart from the "Brainbase MCP" plugin; the fresh-agent test prompts live in `prompts.txt`; a few sentences no longer read as a password-manager command.
- `brainbase-interfaces` names both audience choices wherever an audience is set; `brainbase-orchestration` opens its trigger workflow with the three trigger kinds; `brainbase-skills` states which pin freezes skill contents (a source-string pin does, an agent-version pin does not). Found by the iteration-1 evals and confirmed fixed in iteration 2.

### Added

- `brainbase-mcp-tools`, a fifteenth skill: the reference for operating Brainbase through the Brainbase MCP, with every tool by area, the revision, idempotency and confirmation rules, the calls that spend credits, a CLI-to-MCP command map, and a matrix of what the MCP reaches in each skill. Every other skill now states its MCP coverage (tools, fields only, or none) and what to do when no tool exists. Version 0.2.0.
- Five eval cases for agents working through the Brainbase MCP, four of them with no terminal (33 cases in all). Every eval prompt now asks for the answer in `answer.md`, which the `claude plugin eval` judge needs in order to score the "answer.md ..." assertions; first results are in `docs/evals.md`.
- Two eval cases per skill under `skills/<name>/evals/` in the `claude plugin eval` layout (28 cases, 138 assertions), with the iteration-1 benchmark recorded in `docs/evals.md`: 98% assertion pass rate with the skills versus 16% without.

## 0.1.0 (2026-11-03)

- Initial release: fourteen skills covering the Brainbase platform, the CLI, models and the LLM gateway, sandboxes, orchestration, surfaces, interfaces, benchmarks, evals, permissions, tools, skills, memory, and payments.
- Content grounded in the public docs (docs.brainbaselabs.com) and the public changelog (app.brainbaselabs.com/changelog), snapshot of 2026-11-03.
