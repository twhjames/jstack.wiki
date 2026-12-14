Use [First run](https://github.com/twhjames/jstack/wiki/First-run) to link Cursor. The installer and plugin manifest have been checked locally. Interactive execution and session persistence remain unverified because the tested Cursor launcher lacked an agent command.

## Check discovery

From the installation destination, inspect the router link.

```sh
realpath .cursor/skills/jstack-mode/SKILL.md
```

Expect `<jstack>/.jstack-native/skills/jstack-mode/SKILL.md`. If the generated directory is missing, [rebuild it](https://github.com/twhjames/jstack/wiki/Updates-and-removal). In Cursor, select `/jstack-mode` from the skill picker for one task.

## Keep a mode active

On a client with [Custom Modes](https://cursor.com/docs/context/skills), select `jstack-mode` for a longer session. Check for the active mode badge. Exit the mode to resume ordinary prompts. Linking skills leaves persistent mode off.

## Use the plugin instead

Use the [generated directory](https://github.com/twhjames/jstack/wiki/Updates-and-removal) as the plugin root for a compatible client or distribution workflow. Choose one discovery method per session to avoid duplicate commands. No marketplace listing exists yet.

[Benny](https://github.com/twhjames/jstack/wiki/Benny) has a separate automation setup. Installing the plugin never subscribes it to Slack.

[Host rules](https://github.com/twhjames/jstack/blob/main/skills/jstack-mode/references/hosts.md)　·　[Validation](https://github.com/twhjames/jstack/blob/main/tests/validation.md)
