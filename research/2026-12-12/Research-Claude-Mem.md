# Research on Claude-Mem and task handoff

A changed decision can keep its title. A search tool must distinguish that revision from a second save of the same text. This is the most useful test in [Claude-Mem 17.3.8](https://github.com/thedotmack/claude-mem/tree/6e970f1c41175d19a6958f084145417e373f45f8) for a team that already uses task reports.

## TL;DR

- [What the source is](#what-the-source-is) covers the clients and license.
- [What was useful](#what-was-useful) covers replay and selective reads.
- [What was not useful](#what-was-not-useful) covers retention and overlap.
- [Decision](#decision) gives the result and the trigger for another look.
- [Limits](#limits) separates a source read from a live test.

## What the source is

Alex Newman wrote Claude-Mem. I read commit `6e970f1` on December 12, 2026. A second model turns tool activity into notes. A worker stores the notes in SQLite. An agent can search them in another session.

The [public core](https://github.com/thedotmack/claude-mem/blob/6e970f1c41175d19a6958f084145417e373f45f8/docs/ip-boundary.md) uses Apache 2.0. A copy needs the license and applicable notices. Mark changes and preserve relevant attribution from `NOTICE`. This study copies no code.

## What was useful

The [test for a revised note](https://github.com/thedotmack/claude-mem/blob/6e970f1c41175d19a6958f084145417e373f45f8/tests/memory/manual-note-revisions.test.ts#L12-L34) saves two different deployment decisions under one title. It saves the second one again. The test expects two records and the same ID for both saves of the second decision. A comparison of titles alone fails this test.

The [search skill](https://github.com/thedotmack/claude-mem/blob/6e970f1c41175d19a6958f084145417e373f45f8/plugin/skills/mem-search/SKILL.md#L35-L111) starts with titles and IDs. It reads events near one result before it opens selected notes. Nearby events can reveal a correction. Their dates alone cannot establish that they apply to the same task.

## What was not useful

The [defaults](https://github.com/thedotmack/claude-mem/blob/6e970f1c41175d19a6958f084145417e373f45f8/src/shared/SettingsDefaultsManager.ts#L989-L998) disable full-text search of raw tool data and keep those records without an age limit. With a positive limit, the [cleanup code](https://github.com/thedotmack/claude-mem/blob/6e970f1c41175d19a6958f084145417e373f45f8/src/services/sqlite/tool-uses.ts#L576-L588) deletes only old records that still point to a note. The [observer](https://github.com/thedotmack/claude-mem/blob/6e970f1c41175d19a6958f084145417e373f45f8/plugin/skills/how-it-works/SKILL.md#L20-L28) can send data to a model even with a local database.

The project has [Claude Code hooks](https://github.com/thedotmack/claude-mem/blob/6e970f1c41175d19a6958f084145417e373f45f8/plugin/hooks/hooks.json). Its [Codex installer](https://github.com/thedotmack/claude-mem/blob/6e970f1c41175d19a6958f084145417e373f45f8/src/services/integrations/CodexCliInstaller.ts#L566-L577) registers separate user hooks. [Codex requires trust](https://developers.openai.com/codex/hooks/) for these hooks. Installing only the search skill leaves it without the worker and records it expects.

## Decision

Keep the [existing report](https://github.com/Vasar007/vasar-plugins-marketplace/blob/7d901666ac70ecc26060c3124479aa1d9cded266/essentials/dev-essentials/commands/save-context.md#L58-L92). It records decisions, issues, paths and next steps. The separate handoff skill adds reasons for failed attempts and uses one file at the project root. If a restart repeats an attempt because a report lacked its reason, test a small change to the report first. No candidate needs a new service or a paid test now.

## Limits

I read the manifests, hook definitions, selected skills, storage code and tests. I did not install the package or run its code. The comparison gives no measured gain in answer quality, cost or time.
