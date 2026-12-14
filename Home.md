**jstack** means **Joint Stack** and **James’ Stack**. It’s my personal toolkit for agentic engineering. I use the same skills and playbooks when I switch between Codex and Claude Code.

jstack is agent-agnostic, with first-class support for both agents and optional support for Cursor. Start with **01** to install, or jump to **02** if you’re ready to choose a workflow.

**[First run →](https://github.com/twhjames/jstack/wiki/First-run)**　·　[Choose a workflow](https://github.com/twhjames/jstack/wiki/Choose-a-workflow)　·　[Copy a prompt](https://github.com/twhjames/jstack/wiki/Recipes-and-pitfalls)

---

## How-to guides

| Guide | What you’ll do |
| --- | --- |
| [01 · First run](https://github.com/twhjames/jstack/wiki/First-run) | Install for one agent or both and check the first answer. |
| [02 · Choose a workflow](https://github.com/twhjames/jstack/wiki/Choose-a-workflow) | Decide between the router, a single skill and an ordinary prompt. |
| [03 · Understand the code](https://github.com/twhjames/jstack/wiki/Understand-the-code) | Trace a price to the line that calculates it. Find the decision behind it. |
| [04 · Design a feature](https://github.com/twhjames/jstack/wiki/Design-a-feature) | Decide what happens when a tariff changes after a quote. |
| [05 · Fix a bug](https://github.com/twhjames/jstack/wiki/Fix-a-bug) | Make the boundary failure repeatable and fix it. |
| [06 · Verify a change](https://github.com/twhjames/jstack/wiki/Verify-a-change) | Run the actual CLI and keep the check for next time. |
| [07 · Review and ship](https://github.com/twhjames/jstack/wiki/Review-and-ship) | Check requirements, reproduce a finding and prepare a PR. |
| [08 · Run autonomously](https://github.com/twhjames/jstack/wiki/Run-autonomously) | Set a time limit and leave a handoff. |
| [09 · Improve the stack](https://github.com/twhjames/jstack/wiki/Improve-the-stack) | Turn a recurring mistake into a check. |
| [10 · Recipes and pitfalls](https://github.com/twhjames/jstack/wiki/Recipes-and-pitfalls) | Copy a prompt and see how to correct a common mistake. |

## Try one task

A customer says the shipping calculator charges twice the rate at exactly 500 g. Choose your agent’s command and add the prompt below.

**Codex** `$jstack-mode`　·　**Claude Code** `/jstack-mode`

```text
We charge 275 cents per started 500 g. At 500 g the CLI returns 550.
Reproduce it, fix it and show me the prices at 499, 500 and 501 g.
Keep the changes local.
```

Expect 275, 275 and 550 cents. [Follow the fix](https://github.com/twhjames/jstack/wiki/Fix-a-bug) to see why testing just 499 and 501 g would miss the bug.

## Make it yours

I built jstack after using [Lauren Tan’s pstack](https://github.com/cursor/plugins/tree/main/pstack) and [Matt Pocock’s skills](https://github.com/mattpocock/skills) on my own projects. I kept pstack’s routing, playbooks and verification steps and added skills from Matt for tasks like clarifying requirements and reviewing a change against its spec.

I’ll [review changes from both projects](https://github.com/twhjames/jstack/wiki/Review-upstream-changes) and bring over what fits my workflow. As new models come out, I’ll revisit how much guidance each task needs.

Using Hermes Agent, Devin CLI or another coding agent? Feel free to [fork jstack](https://github.com/twhjames/jstack/fork) and [adapt the skills to your workflow](https://github.com/twhjames/jstack/wiki/Improve-the-stack#adapt-jstack-for-another-agent).

If you have a suggestion for my stack, [open an issue](https://github.com/twhjames/jstack/issues/new) or email me at [jamesteo2701@gmail.com](mailto:jamesteo2701@gmail.com).

## Agent reference

- [Codex](https://github.com/twhjames/jstack/wiki/Codex) · Select a skill, check a link or use worker roles.
- [Claude Code](https://github.com/twhjames/jstack/wiki/Claude-Code) · Load the plugin, compare command names or choose a reviewer.
- [Cursor](https://github.com/twhjames/jstack/wiki/Cursor) · Check discovery and persistent modes in this optional integration.
- [Updates and removal](https://github.com/twhjames/jstack/wiki/Updates-and-removal) · Refresh a build, migrate an older installation or unlink skills.

## Resources

- **Engineering**　[Skills](https://github.com/twhjames/jstack/wiki/Skills) · [Playbooks](https://github.com/twhjames/jstack/wiki/Playbooks) · [Principles](https://github.com/twhjames/jstack/wiki/Principles) · [Benny](https://github.com/twhjames/jstack/wiki/Benny)
- **Sources**　[Upstream review](https://github.com/twhjames/jstack/wiki/Review-upstream-changes) · [What was tested](https://github.com/twhjames/jstack/blob/main/tests/validation.md) · [Import decisions](https://github.com/twhjames/jstack/blob/main/upstream/inventory.md) · [Credits](https://github.com/twhjames/jstack/wiki/Attribution)
