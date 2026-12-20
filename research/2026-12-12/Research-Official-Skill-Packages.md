# How Anthropic packages skills for installation

Two packages contain the same design instructions. Only one gives the user a separate design plugin. A local test also missed a broken file path after a mock move. The proposed fix changes the test suite.

- [What the source is](#what-the-source-is)
- [Point table](#point-table)
- [Candidates](#candidates)
- [What is not confirmed](#what-is-not-confirmed)

## What the source is

On December 12, 2026, I compared two Git snapshots with marketplace commit `7d90166`. Paths under `skills/` and `commands/` on the marketplace side start in `essentials/dev-essentials/`.

- [Anthropic Skills](https://github.com/anthropics/skills/tree/c82f95bc9d46711013adb11f692bcd915f559ce0) of December 4. The catalog metadata says 1.0.0. It lists five groups at the repository root. The 19 skill folders include 18 with Apache 2.0 files. The four document skills carry those files too. I found no license file for `doc-coauthoring` or the whole repository. Use ideas only there.
- [Official plugins](https://github.com/anthropics/claude-plugins-official/tree/c976f697a0dd0ea98e9836908c6954f490674239) of December 11. The catalog has 316 entries. I counted 41 paths under `plugins/`, 14 under `external_plugins/`, 161 URL sources, 99 Git subfolders and one command source. Two other folders under `plugins/` lack a matching entry by name. They are `example-plugin` and `claude-for-manufacturing`.
- The directory has an Apache 2.0 root license. Read each package license too. Of 43 folders under `plugins/`, 42 carry Apache 2.0. The separate `claude-security/LICENSE` reserves rights. Exclude it from reuse. Four channel folders under `external_plugins/` carry Apache 2.0. Do not infer rights for the other ten or the remote targets.
- For Apache material, retain the license and applicable notices, mark modified files and preserve relevant NOTICE credits. Review `THIRD_PARTY_NOTICES.md` and asset terms separately. See [Apache 2.0, section 4](https://www.apache.org/licenses/LICENSE-2.0.html#redistribution). No import is proposed.

## Point table

| Point | Verdict | Place or reason |
| --- | --- | --- |
| Use one root with explicit lists of skills. The skills catalog sets `strict: false` and `source: "./"` at lines 12 to 22. | no change | This catalog has no root plugin manifest. Adding one with that flag and component entries creates a conflict under the [catalog rules](https://code.claude.com/docs/en/plugins/marketplace-reference#strict-mode). Keep separate roots. |
| Install a narrow plugin by name. The official catalog at 1596 to 1602 points to `./plugins/frontend-design`. | already there | `docs/installing.md:7–21` lists separate packages. `tests/test_codex_marketplace.py:18–26` compares both catalogs. |
| A package entry can list several skills. The example group lists twelve at `marketplace.json:24–42`. | no change | A front end trial needs only one. The two `frontend-design/SKILL.md` files match byte for byte. The Git blobs have the same SHA-256 prefix, `d91970639e9f5c`. |
| Resolve components from the installed root. See `plugin-dev/skills/plugin-structure/SKILL.md:256–299`. | already there | `essentials/dev-essentials/CODEX.md:7–9` gives the root and skill paths. `tests/test_rule_references.py:89–95` tests the targets it sees. |
| Find the root of each skill and test its file references. See `plugins/plugin-dev/agents/plugin-validator.md:98–105`. | candidate | `tests/test_rule_references.py:86` skips a fifth group. |
| Use the component directory for commands, agents and hooks. See `plugin-structure/SKILL.md:41–44`. | already there | `docs/authoring.md:7–12` and `tests/test_claude_ai_sync.py:96–108` cover the layout. |
| Let a validation agent inspect skill and hook details. See `plugin-validator.md:86–116`. | no change | A file test can detect the gap. Installing `plugin-dev` 0.1.2 adds seven skills and three agents. Its Claude tests do not prove Codex loading. |
| Inspect a single folder before making a skill archive. See `skills/skill-creator/scripts/package_skill.py:53–88`. | no change | `quick_validate.py:42–56` rejects extra keys. A skill archive also omits package files above the skill. |
| Test a description through a temporary command and a model call. See `scripts/run_eval.py:45–80` in `skill-creator`. | no change | This writes project files and invokes Claude. It cannot prove the path of a skill in a released plugin. Use the existing case runner. |
| Separate hosted status pages from local output. See `plugins/project-artifact/skills/project-artifact/SKILL.md:3–14`. | already there | `skills/create-html-artifact/SKILL.md:4,15–22` excludes hosted pages and keeps the file near the task. |
| Build a stateful application and bundle one HTML file. See `skills/web-artifacts-builder/SKILL.md:9–16`. | no change | `scripts/init-artifact.sh:33–36,58–69` can install pnpm globally. `scripts/bundle-artifact.sh:21,36–44` adds packages and removes old output. The current report needs neither step. |
| Offer a control panel with a live preview and a prompt to copy. See `plugins/playground/skills/playground/SKILL.md:3–16`. | no change | The review at `commands/help-review-pr.md:77–85` needs findings and a persistent file. Prompt export solves another job. |
| Use the catalog rename map for old plugin names. See the directory catalog at lines 9 to 22. | already there | `.claude-plugin/marketplace.json` already has `renames`. It maps plugins. It cannot route one moved skill while the old plugin stays. |
| Test listing cost for a new package. | already there | `tests/test_plugin_cli.py:128–134` requires a budget for each package. Measure each installed combination before a split. |
| Feed a command to distinct explorer, architect and review agents. See `plugins/feature-dev/commands/feature-dev.md:41,78,92,106`. | already there | `skills/feature-pipeline/SKILL.md:13–44` already separates roles and stages. Keep the existing approval modes. |
| Expose a review command with comment tools. See `plugins/code-review/commands/code-review.md:2,19,104`. | no change | A shared review must still work without a comment service. `commands/help-review-pr.md:77–85` gives a local deliverable. No gain supports extra write access. |
| Read a hardcoded event list in a shell script. See `plugins/plugin-dev/skills/hook-development/scripts/validate-hook-schema.sh:38–55`. | no change | The script loops over top-level keys. A wrapped event map has a top-level `hooks` key. A warning on that name cannot prove the nested event is wrong. |
| Place example commands in a skill folder. See `plugins/example-plugin/skills/example-command/SKILL.md:3–16`. | no change | A second command entry can compete for the same task. Keep the existing command and its file route until a client test shows a gap. |

## Candidates

### Find each package before the file tests

If a new group enters the catalog, give this high priority. Otherwise keep this test with the next change of package structure. In a disposable tree I ran the existing root path test on the current skill text at `skills/create-html-artifact/SKILL.md:22`. A valid control file kept the test count above zero. The test passed with a missing `references/notes-root.md` under `design/visual`. It failed for that missing file under `essentials/visual`. Both variants passed with the file present.

Read the local sources from the catalog as in `tests/test_repository_rules.py:34–37`. Apply this list to both loops at `tests/test_rule_references.py:34,86`. Keep the tests for each plugin root. Plant a fifth group with a missing target and a good control. Require a failure that names the missing path. Restore the target and require a pass. A missing package directory must also fail. Keep the rules for one plugin local to it.

No model call can repair a test that never reads a file. The base missed the planted fault. The proposed change has no measured result yet. Use a unit test with no paid comparison. A broader scan risks reading fixtures outside the package. Limit it to registered roots.

### Installation decision

Leave the setup unchanged. For a future isolated Claude trial, the narrow option is `frontend-design@claude-plugins-official` 1.1.1. Its local folder holds one skill, a manifest, licenses and a README. I found no bundled hook or build script there. The skill starts from the subject and audience and asks for a critique. Compare it with the same page, data, model and current tools. Score control states, spacing, chart choice and errors after a resize. Count extra context, tool calls and maintenance on each client. The design text alone cannot replace the local file contract. A native Codex installation and a gain remain unproven.

Before a release adds a new group, the file tests must cover its packages.

## What is not confirmed

I read the two catalogs and inspected local components. I did not fetch remote catalog targets or audit every domain skill, helper, font, script or hook. No installer, external script, release test or model test ran. The catalog shows what it declares. The exact menu labels and behavior in a fresh Codex profile remain untested.

## Related

- [Claude Code loading and cache rules](https://code.claude.com/docs/en/plugins/loading#in-place-and-copied-plugins)
- [Claude Code skill names](https://code.claude.com/docs/en/skills)
- [OpenAI plugin layout](https://developers.openai.com/plugins/build/plugins)
