For a new installation, start with [First run](https://github.com/twhjames/jstack/wiki/First-run). You can use jstack locally without publishing anything to npm or a plugin marketplace.

## Update an installation

1. Review the changes and update the checkout. Before moving it or removing a skill, unlink the old version using the command below.
2. Rerun the [installation command](https://github.com/twhjames/jstack/wiki/First-run) with the same destination and options. Use `both` to refresh Codex and Claude Code together. This picks up new skills and rebuilds the generated copy for Claude Code.
3. Open a fresh session. Run `$jstack-mode help` in Codex or `/jstack-mode help` in linked Claude Code.

## Why .jstack-native exists

[Codex](https://github.com/twhjames/jstack/wiki/Codex) links directly to `skills/`. The installer builds `.jstack-native/` for [Claude Code](https://github.com/twhjames/jstack/wiki/Claude-Code) and [Cursor](https://github.com/twhjames/jstack/wiki/Cursor). It adds the plugin manifests and sets `disable-model-invocation: true` so you choose when a skill runs. It leaves out Codex’s `agents/openai.yaml` files. The build includes the playbooks, examples and docs so relative links work when you take the plugin to another machine.

Keep the directory while Claude Code or Cursor links point into it. Deleting it breaks those links. Git ignores the build, and a Codex-only installation can run without it.

Edit the source files. To refresh or restore the build, run `node scripts/native.mjs` from the checkout. Existing links will point to the new files. If you use `claude --plugin-dir`, reopen Claude Code with the same path.

## Upgrade from code-review

The jstack skill formerly named `code-review` is now `jstack-review`. Follow the [update steps](#update-an-installation) above from the same checkout. The installer retires the old links it owns when you update the full set of skills.

Use `$jstack-review` in Codex or `/jstack-review` in Claude Code and Cursor. In Claude Code, `/code-review` belongs to the built-in reviewer unless another installation overrides it.

For the Claude Code plugin, rebuild or replace the ZIP and use `/jstack:jstack-review`. [Compare the reviewers](https://github.com/twhjames/jstack/wiki/Review-and-ship).

## Remove linked skills

Run the matching command from the original jstack checkout. Even if you installed both agents together, you can remove either one independently.

**Both agents**

```sh
node scripts/install.mjs both /path/to/project --all --remove
```

**Codex**

```sh
node scripts/install.mjs codex /path/to/project --all --remove
```

**Claude Code**

```sh
node scripts/install.mjs claude /path/to/project --all --remove
```

For Cursor, use `cursor`. Use `"$HOME"` for personal links. Omit `--all` to remove just the router. The installer leaves unrelated files and other collections’ links alone.

If you loaded a plugin with `--plugin-dir`, omit the flag next time.

## Move to another machine

Copy or clone the reviewed collection and install again. The links point to local paths. Keep them out of shared commits.

## Upstream checks

Use [jstack-upstream](https://github.com/twhjames/jstack/blob/main/skills/jstack-upstream/SKILL.md) to see what changed in Lauren Tan’s pstack and Matt Pocock’s skills since the last review. A check requires Git, Node.js and network access. It leaves your installation unchanged.

| Installation | Check both projects |
| --- | --- |
| Codex with `--all` | `$jstack-upstream check` |
| Claude Code or Cursor with `--all` | `/jstack-upstream check` |
| Claude Code plugin | `/jstack:jstack-upstream check` |

If you linked only the router, select `$jstack-mode` in Codex or `/jstack-mode` in Claude Code or Cursor and ask “Use jstack-upstream to check both sources.”

The standalone plugin includes the checker and the last reviewed commit ID for each project. To review or apply changes, use a trusted jstack source checkout. The plugin links to the [review guide](https://github.com/twhjames/jstack/wiki/Review-upstream-changes), [import decisions](https://github.com/twhjames/jstack/blob/main/upstream/inventory.md) and [validation record](https://github.com/twhjames/jstack/blob/main/tests/validation.md) on GitHub.

[Attribution](https://github.com/twhjames/jstack/wiki/Attribution)　·　[Contributing](https://github.com/twhjames/jstack/blob/main/CONTRIBUTING.md)
