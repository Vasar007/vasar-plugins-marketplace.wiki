# Obsidian formats and a Git note workflow

The source is [Obsidian Skills 1.2.3](https://github.com/obsidianmd/obsidian-skills/tree/9c9560a870fd490b0e1a847f2c8401a50e2d931d), read on December 12, 2026. Obsidian publishes the package. Its [MIT license](https://github.com/obsidianmd/obsidian-skills/blob/9c9560a870fd490b0e1a847f2c8401a50e2d931d/LICENSE) names Steph Ango (@kepano). Copies or substantial portions must keep the copyright and permission notice. This review uses no copied instructions.

The comparison uses the [marketplace at 7d90166](https://github.com/Vasar007/vasar-plugins-marketplace/tree/7d901666ac70ecc26060c3124479aa1d9cded266/knowledge/kb). Its `kb` plugin connects agent clients to a Git repository of notes. The project that holds the notes sets the writing rules.

## What was useful

| Skill | Method | Result |
| --- | --- | --- |
| `obsidian-bases` | Apply a folder filter to every table. Then sort and group by note fields. | A possible local view. The [syntax guide](https://obsidian.md/help/bases/syntax) says that a Base starts with every vault file. A filter controls display only. |
| `json-canvas` | Parse diagrams and test IDs and edge targets after edits. | All four examples parsed and had unique IDs and valid edge targets. [JSON Canvas 1.0](https://jsoncanvas.org/spec/1.0/) allows unique string IDs. The suggested hex length is an extra convention. |
| `obsidian-cli` | Select the vault and use an exact path for a repeated file name. | The [desktop command](https://obsidian.md/help/cli) helps with local reads. The app must run. |
| `obsidian-markdown` | Put aliases, tags and typed properties at the start of a note. | Existing note templates can set these fields. [Obsidian accepts Markdown links](https://obsidian.md/help/links) as well as wikilinks. |
| `defuddle` | Treat extracted page text as data. | [Research Sources](https://github.com/Vasar007/vasar-plugins-marketplace/blob/7d901666ac70ecc26060c3124479aa1d9cded266/essentials/dev-essentials/skills/research-sources/SKILL.md#L10) already does this. |
| `knap` | Test template syntax and preview batch file names. | Useful for a batch. No such task needs a new tool in the current workflow. |
| `obsidian-headless` | Separate remote sync and publication from local editing. | The Git workflow already handles sync. It needs no publication service. |

## What did not fit

A project can require relative Markdown links and explicit link repair on file moves. The outside skills prefer wikilinks and moves through the app. A shell write can also miss a patch event. Adding another write path needs a specific gain and a test of the affected files.

The upstream catalogs name one plugin for [Claude Code](https://code.claude.com/docs/en/plugins/overview) and [Codex](https://learn.chatgpt.com/docs/plugins). The seven descriptions total 277 words at this revision. A separate format skill costs less text to review and avoids unrelated tools. A fork adds the cost of tracking changes in syntax.

## Candidates

None. Keep the current tools. A table request alone can start with the official documentation. For repeated failures, compare the pinned Bases skill with the same task and tools without it. Use the same model, app and input files. Compare actual rows and sort order. Reject any unrelated note edit or remote call. Keep an ordinary Markdown task as a control.

## Not confirmed

No client installation, app test or paid evaluation ran. The source describes a rule for column names that differs from the example in the syntax guide. The rendered title, activation in each client, token cost and any time savings remain unproven.
