# Contributing

Thanks for helping keep these skills accurate.

1. Read [docs/skill-authoring.md](docs/skill-authoring.md). It explains the layout, the frontmatter, the section order and the grounding rules every skill follows.
2. Ground every change in a public page: [docs.brainbaselabs.com](https://docs.brainbaselabs.com) or the [changelog](https://app.brainbaselabs.com/changelog). Brainbase MCP tool names may also come from the server's own tool list or the official [`BrainbaseHQ/brainbase-mcp`](https://github.com/BrainbaseHQ/brainbase-mcp) package, and CLI command names from `brainbase --help --json`, each cited as [docs/skill-authoring.md](docs/skill-authoring.md) describes. Name the page in the reference file's `Source:` lines and update its `Snapshot:` date.
3. Never commit secret values or realistic-looking tokens. Placeholders only.
4. Rebuild the directory plugins, then run the checks before opening a pull request. `plugins/brainbase-cli` and `plugins/brainbase-mcp` hold copies of skills from `plugins/brainbase`; edit the originals, never the copies.

   ```bash
   node scripts/build-directory-plugins.mjs
   node scripts/validate.mjs
   claude plugin validate .
   claude plugin validate plugins/brainbase
   claude plugin validate plugins/brainbase-cli
   claude plugin validate plugins/brainbase-mcp
   ```

5. If a change alters what a skill teaches, re-run that skill's eval cases (`claude plugin eval plugins/brainbase/skills/<name> --allow-tools Write`; these are billed model runs) and update the case's `case.yaml` or graders when the expected answer moves. See [docs/evals.md](docs/evals.md).
6. Bump `version` in `plugins/brainbase/.claude-plugin/plugin.json`, `plugins/brainbase/.codex-plugin/plugin.json`, the two directory plugins' `plugin.json` files, and the `metadata` block of `.claude-plugin/marketplace.json` together, and add a line to `CHANGELOG.md`.

Pull request titles follow Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`).
