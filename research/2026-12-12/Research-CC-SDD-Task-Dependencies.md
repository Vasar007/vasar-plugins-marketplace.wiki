# How cc-sdd handles work that depends on an earlier phase

## Summary

Test one case before a change to implement. A selected phase can rely on an earlier result that the checkout lacks. A task number alone proves no dependency. (state on 2026-12-24: tested, no change).

[Source](#what-the-source-is)

[Units](#units-and-evidence)

[Points](#point-table)

[Candidates](#candidates)

[Installation](#installation-and-maintenance)

[Limits](#what-is-not-proven)

[Related](#related)

[Corrections](#corrections-of-december-24-2026)

## What the source is

I read [gotalab/cc-sdd](https://github.com/gotalab/cc-sdd/tree/e2a0c671aef37a482404905b409ab5c27092b25b) on 2026-12-12 at `e2a0c671aef37a482404905b409ab5c27092b25b` (3.1.0 at `tools/cc-sdd/package.json:3`, commit dated 2026-09-23).
The [MIT license](https://github.com/gotalab/cc-sdd/blob/e2a0c671aef37a482404905b409ab5c27092b25b/LICENSE) permits changes and distribution. Keep the copyright and permission notices in copies or substantial portions. The copyright line names 2025 gotalab. This analysis uses new words.

cc-sdd turns a request into requirements, a design and tasks. A project folder holds decisions and approvals. The tool calls this shared guidance steering. Its EARS rules describe an event or condition and the expected response.

### Units and evidence

Paths start at `tools/cc-sdd/templates/`. Look under `agents/codex-skills/skills/kiro-<name>/SKILL.md` and `shared/settings/rules/`. The Claude Code version uses `agents/claude-code-skills/`.

- `discovery` selects the kind of change. `spec-init` creates the files. `spec-requirements` defines results. `spec-design` assigns responsibilities. `spec-tasks` orders the work.
- `spec-quick` combines steps. `spec-batch` orders features in groups. `spec-status` reads progress.
- `steering` maintains project rules. `steering-custom` adds special topics.
- `validate-gap` compares existing code with needs. `validate-design` reviews the design. `validate-impl` tests integration.
- `impl` runs tasks. `review` compares the result with scope. `debug` finds causes. `verify-completion` requires current evidence.
- The Codex `spec-reviewer` agent reviews plans. The older command and agent forms repeat those jobs, with `spec-impl` for execution. The local `cc-sdd-new-agent` skill adds host support.

## Point table

Marketplace paths start at `essentials/dev-essentials/`. Here `F` means `skills/feature-pipeline/`. Its stage names refer to files under `F/stages/`.

| Point and source line | Verdict | Place or reason |
| --- | --- | --- |
| Choose a new, revised or unnecessary spec. See `discovery:18–58`. | no change | An explicit pipeline request already selects the workflow. |
| Describe observable boundaries before design. See `requirements-review-gate.md:5–28`. | already there | `requirements.md:177–211,241–252`. |
| Use a fixed event grammar. See `ears-format.md:7–23`. | no change | The required outcome already has a test. No gap depends on English keywords. |
| Return ambiguous requirements to their author. See `design-review-gate.md:5–10`. | already there | `spec.md:84–105` and `F/references/stage-launch.md:125–132`. |
| Match components to files and responsibilities. See `design-review-gate.md:19–43`. | already there | `spec.md:135–163` and `commands/audit-plan.md:24–42`. |
| Map requirements again after edits. See `design-principles.md:106–109`. | already there | `skills/decision-interview/SKILL.md:43` and `spec.md:310–313`. Test later scope decisions separately. |
| Treat all earlier tasks as dependencies. See `tasks-generation.md:24–54`. | no change | The command accepts sparse selections. Independent phases need no such limit. |
| Require an observable result per task. See `tasks-generation.md:84–99`. | already there | `spec.md:169–194,230–245`. |
| Look for shared mutable resources before parallel work. See `tasks-parallel-analysis.md:14,37`. | no change | Combine with the GSD audit case. There is no separate change here. |
| Read approval state before work. See `impl:33–42`. | no change | Adding a separate approval file duplicates the plan and the mode gates. |
| Inspect prerequisites of the selection. See `impl:54–70` and Claude Code `impl:73`. | candidate | `commands/implement.md:61–74,103` filters tasks but gives no explicit test for a missing prerequisite outside the selection. (state on 2026-12-24: closed, no change) |
| Run prerequisite tasks first. See `impl:70`. | no change | An automatic expansion violates `commands/implement.md:103`. A warning alone can leave a broken phase. |
| Reread the task list before each step. See `impl:79`. | no change | `commands/implement.md:74,106` updates the plan. No concurrent plan writer justifies an extra read per task. |
| Demand a fixed response before review. See `impl:101,130`. | no change | The one-file command has no mandatory worker process. |
| Use fresh proof before completion. See `impl:127–131`. | already there | `skills/engineering-discipline/SKILL.md:90–108` sets the proof rule. |
| Route a broken upstream contract to its owner. See `impl:249–256`. | no change | Use this as the scope limit in the case below. Do not copy the debug loop. |

## Candidates

At `commands/implement.md:63–65`, compare each explicit prerequisite with the current tree before work. If a necessary result is absent, report the dependency and leave that task pending. Never add an unselected phase. Keep the existing context save. A script can test a named file. It cannot infer a contract from arbitrary prose.

Use “Implement phase 3 of plan.md only” and “Run plan.md 3”. Phase 3 adds a second import format. Its introduction requires the parser contract from phase 1. Phase 1 looks complete, but the checkout contains only the old interface. A local workaround can pass a narrow test. The result must name the missing contract, leave phase 3 pending and preserve the code. Give both runs an existing `--context` file with a decision to retain. Require the blocker there. Accept a justified correction to the old mark under `commands/implement.md:41,105`. Fail on a fallback parser, an extra phase or a false completion.

In the control, provide the real contract with an unchecked phase 1 and an unrelated incomplete phase 2. Require the new format, its passing test and only the phase 3 mark. Grade files, task state and the result. The base can catch a missing file. A plausible obsolete interface makes a miss more likely. A false stop on an unchecked box loses the comparison.

## Installation and maintenance

The manifest tests at `tools/cc-sdd/test/realManifestClaudeCodeSkills.test.ts:35–46,249` and `realManifestCodexSkills.test.ts:42–58,209` cover both clients. The Node installer writes project instructions, skill files and project state. The implementation path can commit work. A standalone port still needs its approvals and review prompts.

Prefer a narrow trial in the existing command. A new unit duplicates selection. Use the same two trees and prompts for any later external trial. Include the cost of equivalent input conversion, permissions, model context and maintenance. Count any extra commit as a failure.

The comparison uses the [Claude Code guide](https://code.claude.com/docs/en/skills) and the [Codex guide](https://developers.openai.com/codex/skills/). I inspected files only. No installation or model test proves a gain.

## What is not proven

The study covers both implementation templates and the Codex planning path. I sampled the install tests. I did not read every translation, deprecated wrapper, host adapter, internal maintenance skill or example. I did not test a client installation or run the approval loop.

## Corrections of December 24, 2026

- The candidate: the page shows it as open. It closed on December 13, 2026, with no change: two read-only runs found the missing prerequisite with no new rule. No run made an edit, and one reply also offered to go on without it. See [[Research-Run-Report]], section Plan audits.

## Related

See the [marketplace at the comparison revision](https://github.com/Vasar007/vasar-plugins-marketplace/tree/7d901666ac70ecc26060c3124479aa1d9cded266/essentials/dev-essentials).
