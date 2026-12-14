Use [First run](https://github.com/twhjames/jstack/wiki/First-run) for linked skills, including a shared installation with Codex. To load a namespaced plugin instead, [start with the plugin instructions](#use-the-plugin). Choose one method per session.

## Check discovery

For linked skills, inspect the router from the target project. For a personal installation, run the check from your home directory.

```sh
realpath .claude/skills/jstack-mode/SKILL.md
```

Expect `<jstack>/.jstack-native/skills/jstack-mode/SKILL.md`. If the generated directory is missing, [rebuild it](https://github.com/twhjames/jstack/wiki/Updates-and-removal). Plugin users can check for `/jstack:jstack-help` in the command menu.

## Choose a reviewer

- **Find correctness bugs.** Claude Code’s [built-in `/code-review`](https://code.claude.com/docs/en/code-review-local) reviews your current changes or a target such as `/code-review high main...HEAD`. It reports findings by default.
- **Check the spec and project standards.** Use `/jstack-review` with full links or `/jstack:jstack-review` with the plugin. Give it the task or spec and a comparison base. It returns separate reports.

Both commands can coexist. [Compare the same change](https://github.com/twhjames/jstack/wiki/Review-and-ship) or [migrate older links](https://github.com/twhjames/jstack/wiki/Updates-and-removal).

## Use the plugin

From the source checkout, build and validate the plugin. The generated skills set `disable-model-invocation: true` for [explicit invocation](https://code.claude.com/docs/en/skills).

```sh
node scripts/native.mjs
claude plugin validate .jstack-native
JSTACK_DIR="$PWD/.jstack-native"
```

Switch to the target project in the same terminal and run this command.

```sh
claude --plugin-dir "$JSTACK_DIR"
```

If you have the ZIP, skip the build and use `claude --plugin-dir /path/to/jstack-native-plugin.zip` from your target project.

| Task | Linked skills | Plugin |
| --- | --- | --- |
| Route a request | `/jstack-mode` | `/jstack:jstack-mode` |
| Get a design | `/architect` | `/jstack:architect` |
| Check standards and requirements | `/jstack-review` | `/jstack:jstack-review` |
| Find correctness bugs · built-in | `/code-review` | `/code-review` |
| Find a command | `/jstack-help` | `/jstack:jstack-help` |

The plugin registers the `jstack:jstack-agent` worker. When using linked skills, use the [role brief](https://github.com/twhjames/jstack/blob/main/agents/jstack-agent.md) with an available worker. The [Claude Code mapping](https://github.com/twhjames/jstack/blob/main/skills/jstack-mode/references/claude-code.md) explains tool names, delegation and permission limits.

[Updates and removal](https://github.com/twhjames/jstack/wiki/Updates-and-removal)　·　[Claude plugins](https://code.claude.com/docs/en/plugins)　·　[Validation](https://github.com/twhjames/jstack/blob/main/tests/validation.md)
