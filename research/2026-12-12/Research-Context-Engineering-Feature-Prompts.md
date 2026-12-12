# How a feature prompt points to examples

## Summary

A real sample names three missing references. Use it to test the current plan audit. The existing command already asks for the evidence.

[Source](#what-the-source-is)

[Units](#units-and-evidence)

[Points](#point-table)

[Candidates](#candidates)

[Installation](#installation-and-maintenance)

[Limits](#what-is-not-proven)

[Related](#related)

## What the source is

I read [coleam00/context-engineering-intro](https://github.com/coleam00/context-engineering-intro/tree/a2d84b021cee1e2f4e77ba854bba0be8cb319035) on 2026-12-12 at `a2d84b021cee1e2f4e77ba854bba0be8cb319035` (commit dated 2026-03-16).
The [MIT license](https://github.com/coleam00/context-engineering-intro/blob/a2d84b021cee1e2f4e77ba854bba0be8cb319035/LICENSE) permits changes and distribution. Keep the copyright and permission notices in copies or substantial portions. The copyright line names 2025 Cole Medin. This analysis uses new words.

The root guide turns a short feature request into a Product Requirements Prompt. It expects local examples, documentation and tests. The sample names Pydantic AI, Gmail and Brave. Those services are incidental to the comparison.

### Units and evidence

The root `.claude/commands/generate-prp.md` builds a plan. `execute-prp.md` acts on it. `INITIAL.md` is the input. `PRPs/templates/prp_base.md` is the plan form.

The additional examples are separate from that pair.

- The full guide adds `primer` for context, `prep-parallel` and `execute-parallel` for concurrent work, and `fix-github-issue` for issues. It repeats the two PRP commands. `documentation-manager` updates docs. `validation-gates` tests changes.
- Its sample hooks log tool use, inspect shell input, report validation and remind the user about tests. See `claude-code-full-guide/.claude/hooks/example-hook-config.json:1–44`.
- The WISC example loads context through `prime`, `prime-backend`, `prime-frontend`, `prime-isolation` and `prime-workflows`. It uses `plan-feature`, `execute`, `handoff` and `commit` for the delivery steps.
- The foundation example uses `primer`, `create-plan` and `execute-plan`. Its `codebase-analyst` finds patterns and `validator` examines results.
- The MCP, Pydantic AI and template examples each pair a PRP generator with an executor. The Pydantic AI factory assigns planning, dependencies, prompts, tools and validation to separate agents.
- `build-with-agent-team` divides a plan across a team. Its contract step belongs to coordination.

## Point table

Marketplace paths start at `essentials/dev-essentials/`. Here `F` means `skills/feature-pipeline/`. Its stage names refer to files under `F/stages/`.

| Point and source line | Verdict | Place or reason |
| --- | --- | --- |
| Name a feature and its constraints. See `INITIAL.md:1–15`. | already there | `requirements.md:177–220`. |
| Name examples and explain their purpose. See `INITIAL_EXAMPLE.md:8–15`. | already there | `requirements.md:46–81` and `spec.md:74–79` cover precedents. |
| Use the named examples as models. See `INITIAL_EXAMPLE.md:10–13`. | no change | The example refers to absent files. The audit already asks for a real lookup. |
| Inspect local test patterns first. See `generate-prp.md:11–15`. | already there | `spec.md:74–79`. |
| Gather links and snippets. See `generate-prp.md:17–39`. | already there | `requirements.md:40–57` and `spec.md:62–79`. |
| Carry a full before and after tree. See `prp_base.md:50–60`. | no change | `spec.md:135–163` limits the handoff to changed files and callers. |
| Use pseudocode for complex steps. See `prp_base.md:104–110`. | no change | `spec.md:297–303` separates contract from implementation. |
| Write commands and expected results. See `prp_base.md:143–199`. | already there | `spec.md:183–194`. |
| Use Python commands in the sample. See `prp_base.md:196–198`. | no change | These are stack examples. `implementation.md:80–83` uses project commands. |
| Score the chance of success. See `generate-prp.md:67`. | no change | No calibration connects that score to the result. |
| Repeat failed commands until they pass. See `execute-prp.md:26–35`. | no change | The local limit in `implementation.md:90–106` also covers a failure that requires a new decision. |
| Match completed work to the plan. See `execute-prp.md:31–38`. | already there | `commands/implement.md:74,84–98` and `implementation.md:143–145,171–180` track completion and proof. |
| Agree on interfaces before parallel work. See `use-cases/build-with-agent-team/SKILL.md:54–105`. | already there | `spec.md:135–171` defines contracts and order. |

## Candidates

None. I listed the tracked tree at the revision above. The root `examples/` contains only `.gitkeep`. The sample expects a README, `examples/cli.py` and `examples/agent/`. This finding concerns the root example. A user can supply the files.

Give `commands/audit-plan.md:45–56` a plan that names these three paths as existing examples. The report must name the missing references and the search. Then supply all three and require no missing-file report. A simple file test can grade the fixture. The base already asks for this search.

## Installation and maintenance

The root provides Claude Code commands. I found no equivalent Codex package in that tree. A direct copy brings assumptions about web access, tool names, example files and Python. The sample hooks need separate review. A port or new skill duplicates intake and test planning. Keep a plain request and the current audit. For a future comparison use identical files and count invented references, extra reads and missed tests.

The comparison uses the [Claude Code guide](https://code.claude.com/docs/en/skills) and the [Codex guide](https://developers.openai.com/codex/skills/). I inspected files only. No installation or model test proves a gain.

## What is not proven

I read the two root commands, input, example and plan template. I sampled the extended guide, validation material, team skill and sample hooks. I used the tree for the other example roles. I did not run code, test the services, inspect every demo or watch the linked media.

## Related

See the [marketplace at the comparison revision](https://github.com/Vasar007/vasar-plugins-marketplace/tree/7d901666ac70ecc26060c3124479aa1d9cded266/essentials/dev-essentials).
