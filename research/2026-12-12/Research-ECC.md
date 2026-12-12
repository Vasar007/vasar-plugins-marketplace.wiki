# Research on ECC skills and hooks

This study of [ECC 2.2.3](https://github.com/affaan-m/ECC/tree/4adeee6732a12d1540f49a4d50a38ce8c97f9a53) by Affaan Mustafa used commit `4adeee6` of November 19, 2026. The read took place on December 12, 2026. The [MIT license](https://github.com/affaan-m/ECC/blob/4adeee6732a12d1540f49a4d50a38ce8c97f9a53/LICENSE) permits changes and distribution with the copyright and permission notice. The comparison used marketplace commit `7d90166`.

Keep the present tools. If a move adds a package group, make sure that the tests visit the new group.

- [Source](#what-the-source-is)
- [Findings](#what-was-useful)
- [Costs and limits](#what-did-not-fit)
- [Candidate](#candidates)

## What the source is

The [Claude manifest](https://github.com/affaan-m/ECC/blob/4adeee6732a12d1540f49a4d50a38ce8c97f9a53/.claude-plugin/plugin.json) and the [Codex manifest](https://github.com/affaan-m/ECC/blob/4adeee6732a12d1540f49a4d50a38ce8c97f9a53/.codex-plugin/plugin.json) point at the same 328 skill folders. The Codex description says 281. The repository also has a smaller set under `.agents/skills`. It has 49 names, of which 48 occur in the shared tree. The declared plugin path matters more than a count in a description.

Claude has 99 command files and 72 agent files in the standard folders. Twelve older commands sit in a separate archive. Thirteen command names also occur as skill names. The study did not test which entry wins. A plugin skill such as `/ecc:skill-scout` follows the [Claude naming rule](https://code.claude.com/docs/en/skills). In Codex CLI, use [skill selection](https://developers.openai.com/codex/skills) to see the available names.

## What was useful

| Method | Result |
| --- | --- |
| Compare the declared files with the files that tests actually read. | The [compatibility script](https://github.com/affaan-m/ECC/blob/4adeee6732a12d1540f49a4d50a38ce8c97f9a53/scripts/ci/validate-skill-host-compat.js#L323-L371) applies different checks to each copy. Its tests distinguish prose from shell examples. |
| Keep hook files separate. | ECC registers 28 groups for Claude. Its [Codex list](https://github.com/affaan-m/ECC/blob/4adeee6732a12d1540f49a4d50a38ce8c97f9a53/hooks/codex-hooks.json) has one startup group. The [Codex plugin guide](https://developers.openai.com/plugins/build/plugins) describes the override. The marketplace already tests this split. |
| Inspect permissions, file writes and dependencies before selecting a skill. | The [scout](https://github.com/affaan-m/ECC/blob/4adeee6732a12d1540f49a4d50a38ce8c97f9a53/skills/skill-scout/SKILL.md#L72-L105) compares existing tools with a fork and new work. A name match alone cannot show a gain. |
| Distinguish an empty result from an incomplete search. | The [memory tests](https://github.com/affaan-m/ECC/blob/4adeee6732a12d1540f49a4d50a38ce8c97f9a53/tests/lib/memory-read-completeness.test.js#L49-L58) cover an unreadable file and a cut scan. The marketplace needs no extra store to test this distinction. |

## What did not fit

The ECC validator expects a top-level `skills/` folder. This marketplace groups packages one level below each group folder. A direct run at the repository root can report a successful skip. A copy of the skill alone also lacks its Node script.

The plugin declares a [Chrome DevTools server](https://github.com/affaan-m/ECC/blob/4adeee6732a12d1540f49a4d50a38ce8c97f9a53/.mcp.json) via npm. The Claude compaction hook can request a [model summary](https://github.com/affaan-m/ECC/blob/4adeee6732a12d1540f49a4d50a38ce8c97f9a53/scripts/lib/llm-summary.js#L137-L202) of a transcript. This path needs a matching session and a transcript. It can transfer text and consume quota. The memory skill needs a separate runtime. No measured gain justifies these dependencies.

The [compliance example](https://github.com/affaan-m/ECC/blob/4adeee6732a12d1540f49a4d50a38ce8c97f9a53/skills/skill-comply/SKILL.md#L38-L39) calls a dry run free. Its [runner](https://github.com/affaan-m/ECC/blob/4adeee6732a12d1540f49a4d50a38ce8c97f9a53/skills/skill-comply/scripts/run.py#L96-L119) calls the [spec generator](https://github.com/affaan-m/ECC/blob/4adeee6732a12d1540f49a4d50a38ce8c97f9a53/skills/skill-comply/scripts/spec_generator.py#L43-L48) and [scenario generator](https://github.com/affaan-m/ECC/blob/4adeee6732a12d1540f49a4d50a38ce8c97f9a53/skills/skill-comply/scripts/scenario_generator.py#L44-L49) before it tests the flag. Both use `claude -p`. The flag skips scenario execution. The study ran no outside code and measured no charges.

## Candidates

Before a release adds a new group, make sure that the tests read each package in that group. The five loops at `tests/test_rule_references.py:34,86`, `tests/test_work_modes_text.py:98`, `tests/test_model_ladder_text.py:29` and `tests/test_gh_fallback_text.py:50` name the same groups. All 34 current package root references resolve. A new group falls outside those loops.

For a new group, use the catalog to find packages. Test a new package with a missing file and a valid sibling. The first case must name the missing path. After the file returns, both must pass. If a move stays inside a current group, the extra change can wait. A package that takes `create-html-artifact` still needs to resolve its reference to `references/notes-root.md`.

The read covered the manifests, entry files and selected code and tests. It did not cover all specialized units or translated copies. No client trial or paid evaluation ran.
