The collection has **one [router](https://github.com/twhjames/jstack/blob/main/skills/jstack-mode/SKILL.md), 53 specialists and 24 principles**. The [22 playbooks](https://github.com/twhjames/jstack/wiki/Playbooks) guide the router. It opens the files it needs for each task.

See [First run](https://github.com/twhjames/jstack/wiki/First-run) to enable individual commands and [Recipes and pitfalls](https://github.com/twhjames/jstack/wiki/Recipes-and-pitfalls) for examples. The three [Benny workflows](https://github.com/twhjames/jstack/wiki/Benny) stay outside the command picker. The [import inventory](https://github.com/twhjames/jstack/blob/main/upstream/inventory.md) records where each skill came from.

**[Understand](#understand)**　·　[Design](#design)　·　[Build](#build)　·　[Verify](#verify)　·　[Coordinate](#coordinate)　·　[Improve](#improve)

## Understand

| Skill | Reach for it when… |
| --- | --- |
| [jstack-help](https://github.com/twhjames/jstack/blob/main/skills/jstack-help/SKILL.md) | You want a command, setup guidance or help diagnosing a run. |
| [bro](https://github.com/twhjames/jstack/blob/main/skills/bro/SKILL.md) | The previous answer needs a plain-language restatement. |
| [ketchup](https://github.com/twhjames/jstack/blob/main/skills/ketchup/SKILL.md) | You need to catch up on progress and outstanding decisions. |
| [ketchup-video](https://github.com/twhjames/jstack/blob/main/skills/ketchup-video/SKILL.md) | You want the recap as a short subtitled video, if rendering is available. |
| [how](https://github.com/twhjames/jstack/blob/main/skills/how/SKILL.md) | You need to trace what happens at runtime. |
| [why](https://github.com/twhjames/jstack/blob/main/skills/why/SKILL.md) | You need to recover the reason behind an earlier decision. |
| [teach](https://github.com/twhjames/jstack/blob/main/skills/teach/SKILL.md) | You want a guided explanation of a subsystem. |
| [research](https://github.com/twhjames/jstack/blob/main/skills/research/SKILL.md) | A decision depends on a primary source outside the project. |
| [in-your-own-words](https://github.com/twhjames/jstack/blob/main/skills/in-your-own-words/SKILL.md) | You want to check the agent's understanding of your intent. |
| [reframe](https://github.com/twhjames/jstack/blob/main/skills/reframe/SKILL.md) | You need precise vocabulary for an unfamiliar problem. |
| [sharpen](https://github.com/twhjames/jstack/blob/main/skills/sharpen/SKILL.md) | The goal is clear but the prompt lacks a useful constraint. |

## Design

| Skill | Reach for it when… |
| --- | --- |
| [grill-me](https://github.com/twhjames/jstack/blob/main/skills/grill-me/SKILL.md) | You want an interview about a design, without changing files. |
| [grill-with-docs](https://github.com/twhjames/jstack/blob/main/skills/grill-with-docs/SKILL.md) | You want an interview with agreed terms and decisions recorded as you go. |
| [grilling](https://github.com/twhjames/jstack/blob/main/skills/grilling/SKILL.md) | A choice needs a concrete scenario and a recommendation. |
| [domain-modeling](https://github.com/twhjames/jstack/blob/main/skills/domain-modeling/SKILL.md) | Terms, lifecycle states or business rules conflict. |
| [architect](https://github.com/twhjames/jstack/blob/main/skills/architect/SKILL.md) | You need to choose ownership and boundaries before coding. |
| [codebase-design](https://github.com/twhjames/jstack/blob/main/skills/codebase-design/SKILL.md) | Too many callers need to know an implementation detail. |
| [improve-codebase-architecture](https://github.com/twhjames/jstack/blob/main/skills/improve-codebase-architecture/SKILL.md) | You want a visual survey of opportunities to simplify interfaces. |
| [to-spec](https://github.com/twhjames/jstack/blob/main/skills/to-spec/SKILL.md) | Decisions are settled and need a durable contract. |
| [to-tickets](https://github.com/twhjames/jstack/blob/main/skills/to-tickets/SKILL.md) | The work needs independently testable slices and dependency edges. |
| [wayfinder](https://github.com/twhjames/jstack/blob/main/skills/wayfinder/SKILL.md) | Open decisions span more than one session. |

## Build

| Skill | Reach for it when… |
| --- | --- |
| [diagnosing-bugs](https://github.com/twhjames/jstack/blob/main/skills/diagnosing-bugs/SKILL.md) | The failure is hard to reproduce reliably. |
| [tdd](https://github.com/twhjames/jstack/blob/main/skills/tdd/SKILL.md) | You want a failing regression or a feature built one observable behavior at a time. |
| [typescript-best-practices](https://github.com/twhjames/jstack/blob/main/skills/typescript-best-practices/SKILL.md) | You need a TypeScript-specific modeling or narrowing technique. |
| [no-comments](https://github.com/twhjames/jstack/blob/main/skills/no-comments/SKILL.md) | You want a scoped audit of redundant or workaround comments. |
| [technical-writing](https://github.com/twhjames/jstack/blob/main/skills/technical-writing/SKILL.md) | A technical document needs structure for its reader. |
| [unslop](https://github.com/twhjames/jstack/blob/main/skills/unslop/SKILL.md) | A draft needs a plain-language editing pass. |
| [make-bot-ui](https://github.com/twhjames/jstack/blob/main/skills/make-bot-ui/SKILL.md) | A target application needs a private control page for an authorized webhook routine. |
| [wizard](https://github.com/twhjames/jstack/blob/main/skills/wizard/SKILL.md) | A human must complete setup steps in a terminal. |

## Verify

| Skill | Reach for it when… |
| --- | --- |
| [jstack-review](https://github.com/twhjames/jstack/blob/main/skills/jstack-review/SKILL.md) | Check project standards and the original requirements in separate reports. [Compare with Claude Code’s built-in review](https://github.com/twhjames/jstack/wiki/Review-and-ship). |
| [blast-radius](https://github.com/twhjames/jstack/blob/main/skills/blast-radius/SKILL.md) | A change could break a caller outside the diff. |
| [interrogate](https://github.com/twhjames/jstack/blob/main/skills/interrogate/SKILL.md) | You need adversarial probes and reproducible findings. |
| [benchmark-checklist](https://github.com/twhjames/jstack/blob/main/skills/benchmark-checklist/SKILL.md) | A number could change an engineering decision. |
| [create-verification-skill](https://github.com/twhjames/jstack/blob/main/skills/create-verification-skill/SKILL.md) | A project needs a repeatable product driver and feature map. |
| [maintain-verification-skill](https://github.com/twhjames/jstack/blob/main/skills/maintain-verification-skill/SKILL.md) | The feature map may have drifted from the application. |
| [create-formal-verification-skill](https://github.com/twhjames/jstack/blob/main/skills/create-formal-verification-skill/SKILL.md) | A critical invariant needs model checking or a proof. |
| [maintain-formal-verification-skill](https://github.com/twhjames/jstack/blob/main/skills/maintain-formal-verification-skill/SKILL.md) | The code, assumptions or verifier have changed. |
| [statechart](https://github.com/twhjames/jstack/blob/main/skills/statechart/SKILL.md) | You want to inspect a TLC counterexample or a Lean proof graph. |

## Coordinate

| Skill | Reach for it when… |
| --- | --- |
| [figure-it-out](https://github.com/twhjames/jstack/blob/main/skills/figure-it-out/SKILL.md) | A cross-cutting goal has no narrower playbook. |
| [arena](https://github.com/twhjames/jstack/blob/main/skills/arena/SKILL.md) | Independent attempts at the same problem would reveal alternatives. |
| [swarm](https://github.com/twhjames/jstack/blob/main/skills/swarm/SKILL.md) | Disjoint investigations or implementation slices can run independently. |
| [show-me-your-work](https://github.com/twhjames/jstack/blob/main/skills/show-me-your-work/SKILL.md) | You need a private decision trail with evidence. |
| [jstack-setup](https://github.com/twhjames/jstack/blob/main/skills/jstack-setup/SKILL.md) | You want to preview or configure optional per-role models and effort. |
| [handoff](https://github.com/twhjames/jstack/blob/main/skills/handoff/SKILL.md) | Another session needs a concise transfer note. |
| [recall](https://github.com/twhjames/jstack/blob/main/skills/recall/SKILL.md) | You want to reconstruct context from authorized workspace history. |
| [setup-matt-pocock-skills](https://github.com/twhjames/jstack/blob/main/skills/setup-matt-pocock-skills/SKILL.md) | A project needs tracker mappings or domain documentation conventions. |
| [triage](https://github.com/twhjames/jstack/blob/main/skills/triage/SKILL.md) | You are classifying a maintainer queue with agreed label roles. |

## Improve

| Skill | Reach for it when… |
| --- | --- |
| [jstack-upstream](https://github.com/twhjames/jstack/blob/main/skills/jstack-upstream/SKILL.md) | Check pstack and Matt Pocock’s skills on demand, review differences and apply approved updates. |
| [reflect](https://github.com/twhjames/jstack/blob/main/skills/reflect/SKILL.md) | A session contains a lesson worth considering for reuse. |
| [correct](https://github.com/twhjames/jstack/blob/main/skills/correct/SKILL.md) | A recurring error deserves a structural fix. |
| [automate-me](https://github.com/twhjames/jstack/blob/main/skills/automate-me/SKILL.md) | You want a private skill for personal working preferences. |
| [writing-for-agents](https://github.com/twhjames/jstack/blob/main/skills/writing-for-agents/SKILL.md) | You are authoring a skill or project instructions. |
| [no-prose](https://github.com/twhjames/jstack/blob/main/skills/no-prose/SKILL.md) | You want to replace instructions with executable checks or test their removal. |

## Principles

The [principle index](https://github.com/twhjames/jstack/wiki/Principles) lists 24 decision rules. Each lives in its own file so the agent can open just the one it needs. For instance, [Attack the Premise](https://github.com/twhjames/jstack/blob/main/skills/principle-attack-the-premise/SKILL.md) helps after repeated failed fixes, while [Prove It Works](https://github.com/twhjames/jstack/blob/main/skills/principle-prove-it-works/SKILL.md) asks for evidence from the real artifact.

## Optional tools

These tools are specific to the workflows that use them.

- **Statechart** can use mise to obtain toolchains. To supply your own, set `TLA2TOOLS` to the absolute path of the TLC jar with Java 11+ on PATH, or `LEAN_SYSROOT` to a Lean 4.34.1 installation. Check downloads and run only trusted models, views and projects.
- **GitHub PR watcher** uses Bun, a frozen lockfile and authenticated `gh`. First use installs dependencies in the checkout. GitLab tracker templates use `glab`.
- **Worktree audit** uses Bash and Git with optional `jq`, `rg` and forge access. It reads session exports only if you supply a project directory with `JSTACK_TRANSCRIPT_DIR`.

[Playbooks](https://github.com/twhjames/jstack/wiki/Playbooks)　·　[How routing works](https://github.com/twhjames/jstack/wiki/Choose-a-workflow)　·　[Installation and updates](https://github.com/twhjames/jstack/wiki/Updates-and-removal)
