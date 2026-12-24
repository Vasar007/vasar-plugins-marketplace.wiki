# How OpenSpec keeps a change consistent

## Summary

After a scope change, align the plan files. Keep the existing archive process. No separate OpenSpec integration earns a trial.

[Source](#what-the-source-is)

[Units](#units-and-evidence)

[Points](#point-table)

[Candidates](#candidates)

[Installation](#installation-and-maintenance)

[Limits](#what-is-not-proven)

[Corrections](#corrections-of-december-24-2026)

[Related](#related)

## What the source is

I read [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec/tree/f3909b98bcf33c2c67ea7eb8d99287119ed89c43) on 2026-12-12 at `f3909b98bcf33c2c67ea7eb8d99287119ed89c43` (2.4.0 in `package.json:3`).
The [MIT license](https://github.com/Fission-AI/OpenSpec/blob/f3909b98bcf33c2c67ea7eb8d99287119ed89c43/LICENSE) permits changes and distribution. Keep the copyright and permission notices in copies or substantial portions. The copyright line names 2025 FISSION AI INC. This analysis uses new words.

OpenSpec records the difference between a proposed change and the current behavior. A schema lists the files and their dependencies. The CLI reports progress. An agent judges whether the files agree.

[Issue 368](https://github.com/Vasar007/vasar-plugins-marketplace/issues/368) removed the dedicated command. The marketplace changelog at lines 858 and 877 to 886 also records the change to plan inputs. This review covers the current skills. It gives no reason to restore the old interface.

### Units and evidence

Read the following names under `skills/openspec-<name>/SKILL.md`. The router is `skills/openspec/SKILL.md`.

- The router selects a workflow. `onboard` walks through a small task. `explore` investigates the request.
- `new-change` creates a change. `continue-change` writes the next file. `ff-change` prepares the required files. `propose` takes a request through planning.
- `update-change` revises the plan. `apply-change` implements it. `verify-change` compares the result with it.
- `sync-specs` merges changes to requirements. `archive-change` closes one change. `bulk-archive-change` resolves overlaps across changes.

`src/core/profiles.ts:14` puts propose, explore, apply, update, sync and archive in the core set. The repository also has local skills to draft, write and review OpenSpec docs and to release the tool. They serve its maintainers. Below, `schema` means `schemas/spec-driven/schema.yaml`.

## Point table

Marketplace paths start at `essentials/dev-essentials/`. Here `F` means `skills/feature-pipeline/`. Its stage names refer to files under `F/stages/`.

| Point and source line | Verdict | Place or reason |
| --- | --- | --- |
| Separate the reason, behavior and design. See `schema:13–18,60–69`. | already there | `requirements.md:177–220,241` and `spec.md:33–38`. |
| Look for an existing capability before adding one. See `schema:21–33`. | already there | `requirements.md:46–48,81` and `commands/audit-plan.md:45–52` cover prior work and code. |
| Permit an explicit omission for a change with no new behavior. See `schema:36–42`. | no change | The pipeline still needs a test plan for a refactor. |
| Distinguish an addition, edit, removal and rename. See `schema:97–100`. | no change | The project uses ordinary plans. No shared inventory of named requirements needs these operators. |
| Give each scenario a trigger and an outcome. See `schema:103–109`. | already there | `requirements.md:250` and `spec.md:230–245` require testable cases. |
| Set heading levels and flag long descriptions. See `schema:103–109`. | no change | These rules serve the parser. A heading count cannot prove behavior. |
| Record tradeoffs, risks and rollback. See `schema:178–186`. | already there | `spec.md:100–127,199–207` covers decisions, migrations and failures. |
| Order tasks and define a result for each. See `schema:217–231`. | already there | `spec.md:169–194,310–313` links tests and ordered steps. |
| Leave later workflow actions outside the tracked work. See `schema:221–225,255–259`. | no change | `commands/implement.md:49–51` accepts plain bullets too. Do not treat this format as a portable task list. |
| Distinguish file presence from completeness. See `update-change:76–81`. | already there | `F/references/stage-launch.md:135–146` tests headings. `spec.md:309–313` sets separate content criteria. |
| Block work on absent inputs. See `src/commands/workflow/instructions.ts:592–673`. | no change | The graph belongs to the schema. A selected phase can instead name a prerequisite in prose. |
| Revise related files in either direction. See `update-change:71–81`. | already there | `skills/decision-interview/SKILL.md:43` requires the rewrite. `F/references/checkpoint-protocol.md:90–92` handles a new spec run. |
| Keep code edits out of a plan revision. See `update-change:93–107`. | already there | `commands/audit-plan.md:75` keeps the audit read only. The audit makes no revisions either. |
| Leave deferred work incomplete. See `apply-change:129,201–202`. | no change | This supports the scope test below. A task left open differs from an accepted scope change. |
| Separate missing evidence from completion. See `verify-change:67–93`. | already there | `implementation.md:132–145` and `skills/engineering-discipline/SKILL.md:90–108` require proof. |
| Merge only selected changes and keep other scenarios. See `sync-specs:61–79,126–132`. | no change | An ordinary plan has no main spec store to merge into. |
| Permit retirement only for a named, safe path. See `sync-specs:135–157`. | no change | Removal of a capability file has no equivalent in task completion. |
| Warn about unfinished work. See `archive-change:81–117` and `src/core/archive.ts:1623–1658`. | no change | The CLI can proceed with consent. A warning cannot replace a merge gate. |
| Test the destination before writes and after a pause. See `archive-change:125,153,198`. | no change | The marketplace delegates task closure after merge. It owns no spec archive. |
| Wait for sync and read back all deltas before moving. See `archive-change:168–187`. | no change | No local sync step needs this guard. |
| Resolve overlapping changes against actual code. See `bulk-archive-change:120–152,193`. | no change | Batch archive order belongs to projects with shared specifications. |

## Candidates

No separate candidate. Use `update-change:73` as a control for the BMAD scope test. If a decision drops a feature, a test for that feature must leave the active plan too. Keep the original request intact. A proposal alone changes no scope.

An inline decision at `F/SKILL.md:119` can bypass the refresh at `F/references/checkpoint-protocol.md:91`. Feedback at `F/SKILL.md:137` already reruns the spec. Test both paths before adding a rule. The maintainer can decide after the comparison. (state on 2026-12-24: tested, no change)

## Installation and maintenance

`src/core/config.ts:91,95` lists both Claude Code and Codex. The CLI needs Node.js 22.20.0 or later (`package.json:60`). It writes skills and planning state. Review metrics before use. `src/telemetry/opt-out.ts:15–29` reads two opt-out variables.

The CLI can test required files and collisions. It cannot settle the scope decision from file presence. Use the existing spec stage for a trial. A new skill or a copied schema adds a second plan format. A direct trial needs an isolated store and the same changed decision on both sides. Count stale tests, wrong edits, extra files and tokens.

The comparison uses the [Claude Code guide](https://code.claude.com/docs/en/skills) and the [Codex guide](https://developers.openai.com/codex/skills/). I inspected files only. No installation or model test proves a gain.

## What is not proven

I compared the schema, skill instructions, template for updates, status logic, archive paths and selected tests. See `test/commands/apply-instructions-blocked.test.ts` and `test/core/templates/archive-existing-target.test.ts`. I did not read every CLI branch, website, local publishing skill, historical change or test. No live archive, forced conflict, telemetry capture or cross-client run took place.

## Corrections of December 24, 2026

- The scope test: the page asks for a test before a new rule. Three read-only runs on scope decisions took place on December 13, 2026. An agreed delay removed the work and its test, and an open proposal led to a question. So the stage text stays. No run covered a real edit. See [[Research-Run-Report]], section Plan audits.

## Related

See the [marketplace at the comparison revision](https://github.com/Vasar007/vasar-plugins-marketplace/tree/7d901666ac70ecc26060c3124479aa1d9cded266/essentials/dev-essentials).
