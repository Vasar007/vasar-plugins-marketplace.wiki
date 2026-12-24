# Where a portable skill ends and a plugin starts

Keep the two native catalogs. All 48 skill names match their folders. Twelve entry files reach into their plugin root. A user who copies only the HTML skill loses the file that selects the output folder. (corrected on 2026-12-24, see below)

- [What the source is](#what-the-source-is)
- [Point table](#point-table)
- [Candidates](#candidates)
- [What is not confirmed](#what-is-not-confirmed)
- [Corrections of December 24, 2026](#corrections-of-december-24-2026)

## What the source is

I read three Git snapshots on December 12, 2026. The comparison uses marketplace commit `7d90166`.

- [Agent Skills](https://github.com/agentskills/agentskills/tree/83021e2be457a9b6679148719c1f6074f0ad975e) of November 4 includes the specification and Python reference tool `skills-ref` 0.1.0. The root file gives [Apache 2.0](https://github.com/agentskills/agentskills/blob/83021e2be457a9b6679148719c1f6074f0ad975e/LICENSE). Keep that license, attribution and applicable notices. Mark changes and retain relevant NOTICE text.
- [AGENTS.md](https://github.com/agentsmd/agents.md/tree/d001185d792eb6402a58e4cbef1c228b309ec25d) of September 10 is a website. Its package version 0.1.0 describes the site. The Markdown convention has no version in its FAQ. Its [MIT license](https://github.com/agentsmd/agents.md/blob/d001185d792eb6402a58e4cbef1c228b309ec25d/LICENSE) names OpenAI.
- [Vercel skills CLI 1.10.1](https://github.com/vercel-labs/skills/tree/d6a9216cb6f70efaec9906aa923dd4a3d4b1f5a3) of December 11 includes discovery, installation and updates. Its [MIT license](https://github.com/vercel-labs/skills/blob/d6a9216cb6f70efaec9906aa923dd4a3d4b1f5a3/LICENSE) names Vercel. For both MIT sources keep copyright and permission notices with copies. Read `ThirdPartyNoticeText.txt` for dependencies. A fetched skill has its own terms.
- The client rules come from [Claude Code memory](https://code.claude.com/docs/en/memory#agents-md), [Codex instructions](https://learn.chatgpt.com/docs/agent-configuration/agents-md) and [OpenAI plugin files](https://developers.openai.com/plugins/build/plugins).

## Point table

| Point | Verdict | Place or reason |
| --- | --- | --- |
| Require `name` and `description`. Match the folder and limit the name to 64 characters. See `docs/specification.mdx:19–32,58–65`. | already there | The 48 marketplace entries match their folders by name. `essentials/dev-essentials/skills/create-html-artifact/SKILL.md:2–3` is one example. |
| Limit the description to 1,024 characters. See `skills-ref/src/skills_ref/validator.py:10–12,70–85`. | already there | The longest single description line value in this scan was 414 characters. See also `tests/test_claude_ai_sync.py:135–143` for a separate client constraint. |
| Reject every extra key. See `validator.py:14–23,103–114,131–145` and `skills-ref/tests/test_validator.py`. | no change | All 48 entries contain keys outside this tool’s list. I counted 43 with `when_to_use`, nine with `argument-hint`, two with `disable-model-invocation` and one with `user-invocable`. The sets overlap. This is a prediction about that tool only. (corrected on 2026-12-24, see below) |
| Load the entry first and detail files on demand. See `docs/specification.mdx:216–236`. | already there | `essentials/dev-essentials/skills/create-documentation/SKILL.md:11–14` routes the visual details to a reference. |
| Declare extra runtime requirements only where needed. See `docs/specification.mdx:29–32`. | already there | `AGENTS.md:38` asks for the runtime assumption in the unit. Put client steps in local references. |
| Treat `allowed-tools` as experimental. See `docs/specification.mdx:32`. | no change | A front matter field cannot prove effective permissions on both clients. Keep the Codex hook tests at `tests/test_codex_marketplace.py:38–60`. |
| Keep project instructions as plain Markdown. See `components/FAQSection.tsx:13–20`. | already there | `AGENTS.md:3,39` sets the repository rule. A separate generated copy risks drift. |
| Prefer nearby project rules. See `components/HowToUseSection.tsx:35–38`. | no change | The FAQ is too broad for a universal loader. Codex walks to the working directory and prefers an override file. Claude also considers parent Claude files. Test the actual start directory. |
| Read local Claude catalog sources and skip remote objects. See `src/skills/plugin-manifest.ts:49–80`. | already there | `tests/test_repository_rules.py:34–37` already reads the local sources. Use that approach in the remaining package tests. |
| Search explicit skill paths and the default skills folder. See `src/skills/plugin-manifest.ts:90–101`. | no change | Discovery only makes a folder a candidate. It does not carry a command, package rule or hook with the skill. |
| Attach the group name to an explicit path. See `src/skills/plugin-manifest.ts:105–127` and `src/skills/discovery.ts:262–268`. | no change | The label can differ from a Claude invocation. `tests/plugin-manifest-discovery.test.ts:11–32` tests discovery. It does not run the installed workflow. |
| Pick a directory per client. See `src/agents/definitions.ts:277–284,326–332`. | no change | The default project paths are `.claude/skills` and `.agents/skills`. The Codex package path in `docs/installing.md:7–28` uses the marketplace. Keep one route per client. |
| Copy one skill directory or link an installed copy. See `src/agents/installer.ts:420–469,560–637`. | no change | Eleven entries in `dev-essentials` reference `references/notes-root.md` at package level. `knowledge/kb/skills/setup/SKILL.md:9` also uses the plugin root. A plain copy cannot preserve those paths. |
| Record origin, commit and content hash in a lock file. See `src/lock/local.ts:14–51`. | no change | A second update mechanism for the same skill gives two sources of truth. No current task needs both. |
| Send usage data unless the user opts out. See `src/utils/telemetry.ts:60–99`. | no change | A search utility adds network traffic and install access. Inspect its audit calls separately. The telemetry switch alone gives no proof of offline use. |
| Search before installation and examine the result. See `skills/find-skills/SKILL.md:43–73,95–103`. | no change | The search rank does not test the current task. The suggested global install skips prompts. No regular installation is justified. |
| Use a different package manifest for each runtime that needs one. | already there | `docs/authoring.md:7–10` and `tests/test_codex_marketplace.py:27–60` keep the same name and version and separate hooks. The OpenAI documentation still lists the compatibility manifest. |

## Candidates

No independent change to a skill. Combine one documentation example with the first-use guide. In `docs/installing.md:23–28`, explain that a folder copy can omit files. The current guide already uses package installation. Do not promise support for the copy route.

For a free test, take only `essentials/dev-essentials/skills/create-html-artifact/`. Trace line 22 of its entry file. Require the rule for the output directory to resolve within the installed package. The full plugin contains it. The isolated folder does not. This comparison tests a file dependency. A model run cannot make the missing file appear. A second test can compare the same valid and invalid package in each catalog.

Keep the installer out of shared workflows. It runs through Node, can write user or project files and has separate updates and telemetry. A new search skill duplicates discovery. A native install already carries the needed files. For a future trial, require a real skill that the native path cannot deliver. Fix the model, inputs and permissions. Compare native installation, a local change and the pinned installer in clean profiles. Require correct output, complete resources, no unwanted writes and a clean removal. Record traffic, tokens, update work and time. No such gap appeared here.

[PR 470](https://github.com/Vasar007/vasar-plugins-marketplace/pull/470) added review examples for both clients. The guide explains why the full plugin folder matters.

## What is not confirmed

I examined the specification, validator, site components, discovery and copy code, lock fields and selected tests. I did not run the CLI, the reference validator or client installation. I did not inspect every agent adapter, provider, automation, dependency or test. Extra keys do not demonstrate a runtime failure. The project needs separate activation tests before any change to trigger text. (corrected on 2026-12-24, see below)

## Corrections of December 24, 2026

- Extra keys: the page saw no effect of them on Codex. The [Codex parser](https://github.com/openai/codex/blob/rust-v0.180.0/codex-rs/skills/src/parser.rs) at `rust-v0.180.0` reads `name`, `description` and `metadata.short-description` only, so `when_to_use` never reaches Codex. The [Codex skill guide](https://learn.chatgpt.com/docs/build-skills) says that since version 0.176.0 the first skill list also omits each description by default.
- Files outside the skill folder: the page counted twelve entry files. At commit `7d90166`, 12 name the plugin root or a file at that level, and 16 more link to a sibling skill. A copy of one folder breaks 28 of 48.

## Related

- [Agent Skills specification](https://agentskills.io/specification)
- [AGENTS.md convention](https://agents.md/)
- [Claude Code skill discovery](https://code.claude.com/docs/en/skills)
