# How PRP hands a plan to the implementer

## Summary

Use the missing prerequisite as a control for the selected phase test (state on 2026-12-24: tested, no change). The complete PRP workflow also publishes plans and delivers changes. Those actions exceed a local plan request.

[Source](#what-the-source-is)

[Units](#units-and-evidence)

[Points](#point-table)

[Candidates](#candidates)

[Installation](#installation-and-maintenance)

[Limits](#what-is-not-proven)

[Corrections](#corrections-of-december-24-2026)

[Related](#related)

## What the source is

I read [Wirasm/prp](https://github.com/Wirasm/prp/tree/435292597e7b04f64f8f275da9d2c985c4251281) on 2026-12-12 at `435292597e7b04f64f8f275da9d2c985c4251281` (commit dated 2026-10-02. The plugin manifest gives no version).
The [MIT license](https://github.com/Wirasm/prp/blob/435292597e7b04f64f8f275da9d2c985c4251281/LICENSE) permits changes and distribution. Keep the copyright and permission notices in copies or substantial portions. The copyright line names 2025-2026 Rasmus Widing. This analysis uses new words.

PRP means Product Requirements Prompt. The planning skill combines user outcomes, code evidence, work items and proof. This repository also supplies a Claude Code plugin and a separate set of files for Codex.

### Units and evidence

Read names below with the `prp-` prefix under `plugins/prp-core/skills/`. Numbers refer to `SKILL.md` unless a path follows the name.

- `prd` explores a product need. `prd-update` changes its status. `issue-contract` decides readiness. `plan` writes the plan. `spike` tests an assumption.
- `codebase-question` describes current code. `research-team` coordinates research. `debug` investigates a failure.
- `implement` acts on the plan. `loop` repeats work. `commit` records changes. `pr` opens a pull request. `review` judges changes.
- `issue` owns one change. `deliver` directs specialists. `orchestrate` coordinates worktrees. `maintainer-triage` disposes of incoming work.
- `worklist` shows open work. `companion` renders plans and reviews. `technical-writing` writes docs. `bro` simplifies prose. `meta-skill` writes skills.

The agents `codebase-explorer`, `codebase-analyst`, `web-researcher` and `root-cause-analyzer` find code, explain it, research sources and diagnose failures. `code-reviewer`, `code-simplifier`, `comment-analyzer`, `docs-impact-agent` and `pr-test-analyzer` cover review, simplicity, comments, docs and tests. `seam-analyzer` inspects interfaces. `silent-failure-hunter` finds hidden errors. The local `gpui-researcher` covers a UI library. The Stop hook guards team research.

## Point table

Marketplace paths start at `essentials/dev-essentials/`. Here `F` means `skills/feature-pipeline/`. Its stage names refer to files under `F/stages/`.

| Point and source line | Verdict | Place or reason |
| --- | --- | --- |
| Separate current issue decisions from older discussion. See `plan:22–51`. | already there | `requirements.md:40–49` collects related decisions. `spec.md:100–127` resolves them. |
| State the problem and the expected outcome. See `issue-contract:33–57`. | already there | `requirements.md:177–211` sets scope and criteria. |
| Look for missing prerequisites. See `issue-contract:79–87`. | no change | Use the cc-sdd selection test. No second readiness workflow. |
| Reproduce a defect before planning a repair. See `plan:78–82`. | no change | A read-only audit can report an untested theory. It need not run an application. |
| Test costly assumptions before design. See `plan:88–125`. | already there | `skills/engineering-discipline/SKILL.md:90–108` sets the proof standard. |
| Keep an outcome and its focused test together. See `plan/references/task-format.md:3–22,36–45`. | already there | `spec.md:183–194,310–311` and `implementation.md:74–83`. |
| Identify work across revisions. See `plan:158`. | already there | `F/references/stage-launch.md:23–26` and `F/SKILL.md:103` keep state per task. |
| Publish a full issue plan and read back the comment. See `plan:175–192`. | no change | The task can contain local paths. `skills/engineering-discipline/SKILL.md:47–54` keeps internal material out of public work. |
| Generate a visual copy. See `plan:197–202`. | already there | `F/SKILL.md:111–115` and `plan-artifact.md:37–43`. |
| Read later issue comments before coding. See `implement:46`. | no change | A local plan need not have an issue. No incident shows a late correction that the current task intake missed. |
| Stop on a missing foundation. See `implement:52`. | no change | Use this negative control in the cc-sdd case. The same change belongs in one command. |
| Keep evidence and deviations in a report. See `implement/templates/implementation-report.md:11–33`. | already there | `commands/implement.md:84–98` and `skills/engineering-discipline/SKILL.md:90–108`. |
| Proceed to commit and pull request. See `implement:155–159`. | no change | `commands/implement.md:24–31,76–82` keeps commit and push optional. |
| Treat a second stop as a possible loop. See `hooks/prp-research-team-stop.sh:90–92`. | no change | No research team hook belongs in the plan command. |

## Candidates

None in addition to the selected phase test. A plan that calls a missing primitive must not cause the implementer to add an unrequested substitute. A repeatable failure on a later issue correction can justify a separate study of issue intake.

## Installation and maintenance

`plugins/prp-core/hooks/hooks.json:3–8` declares a Stop script. `scripts/sync_plugin.py:16–32,94–95` describes separate Codex output and excludes team research. The Codex `.agents/skills/prp-implement/SKILL.md:10` also expects delivery. Follow current client docs for discovery. Do not copy a personal sync procedure.

A direct trial requires isolated Git and a tracker substitute. Record any attempt to post or commit. Compare both clients separately with the local command on the same missing prerequisite. Include the plan conversion and extra context. Extending one selection step costs less to maintain than a second delivery workflow or a fork of it.

The comparison uses the [Claude Code guide](https://code.claude.com/docs/en/skills) and the [Codex guide](https://developers.openai.com/codex/skills/). I inspected files only. No installation or model test proves a gain.

## What is not proven

I examined the current plan and implementation paths, task template, hook and sync script. I sampled adjacent roles. I excluded the old command archive, experiments, historical plans and most agent bodies. I did not run hooks, compare generated files byte for byte or test any network action.

## Corrections of December 24, 2026

- The selected phase test: the page shows it as open. It ran on December 13, 2026. Two read-only runs found the missing prerequisite with no new rule, so it closed with no change. No run made an edit, and one reply also offered to go on without it. See [[Research-Run-Report]], section Plan audits.

## Related

See the [marketplace at the comparison revision](https://github.com/Vasar007/vasar-plugins-marketplace/tree/7d901666ac70ecc26060c3124479aa1d9cded266/essentials/dev-essentials).
