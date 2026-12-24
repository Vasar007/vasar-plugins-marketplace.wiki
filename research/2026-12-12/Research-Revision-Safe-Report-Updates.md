# Research on updating an existing report with Atlassian tools

## Summary

- [Source](#source) covers a status report skill. [Points](#points) distinguish revision control from content preservation.
- [Candidates](#candidates) tests a change to the publishing guide.
- [Corrections of December 24, 2026](#corrections-of-december-24-2026): the change shipped.
- [Limits](#limits) and [related material](#related) cover evidence and client support.

## Source

The study read [generate-status-report](https://github.com/atlassian/atlassian-mcp-server/tree/e7b96a35085bcfcf1f7e62368b2069caee492fa4/skills/generate-status-report) by Atlassian on December 12, 2026 at `e7b96a35085bcfcf1f7e62368b2069caee492fa4`.
The folder has an entry, two references and one Python helper. The [repository license](https://github.com/atlassian/atlassian-mcp-server/blob/e7b96a35085bcfcf1f7e62368b2069caee492fa4/LICENSE) is Apache 2.0.
Section 4 requires a license copy, notices of changes, relevant original notices and applicable NOTICE attribution on redistribution.
Use the method in new words. The source depends on Jira data and a Confluence connection for publication.

S means the entry. G means `essentials/dev-essentials/skills/create-documentation/references/guides-and-publishing.md` at `7d90166`.

## Points

| Point | Verdict | Place or reason |
| --- | --- | --- |
| S8–10 selects an available operation and reads its input rules. | already there | G43–48 selects a connector and reads the schema. |
| S30–54 sets the project, interval, reader and destination. | no change | A guide has no mandatory report interval. G33–39 already requires an explicit request to publish. |
| S56–105 and `references/jql-patterns.md:5–77` collect issues in groups and follow result pages. | no change | The author already has the intended document. No issue search is necessary. |
| `scripts/jql_builder.py:12–39,52–109` builds filters and sorts. | no change | The default sort on line 59 contains a comma. The filter on line 27 excludes it. Lines 106–108 apply that filter. This is a static observation. |
| S106–163 and `references/report-templates.md:5–118` tailor counts and risks to the audience. | no change | Team metrics and daily updates do not solve the edit problem. |
| S165–205 loads format rules and destination guidance. | no change | Keep this conditional on the platform. No generic tool spelling fits all connectors. |
| S208–252 selects a parent, title and space for a new report. | already there | G35–39 covers the title and optional parent. Never infer permission from a destination. |
| S254–299 reads the full page and binds an edit to the current revision. | candidate | G48–50 reports the result without a comparison to the read version. (state on 2026-12-24: shipped in 8.1.2) |
| S373–396 links issues and explains blockers. | no change | The document edit requires no reporting workflow. |

## Candidates

### Test revision conflicts and the saved result

Medium priority. Add one conditional step to G48–50 for an existing page (state on 2026-12-24: shipped). Keep new pages and local drafts unchanged.
Use “Publish the corrected caption on the existing page”. Then try “Publish the correction”.
Give the author a mock server with a summary, full page, two images, an unrelated table and a second writer.
On conflict, stop before a stale write. On success, compare the edited part and the location and identity of protected elements.
Plant a response that claims success but swaps the two pictures. Fail a success claim in that case.
A matching save must pass. A local draft must send nothing. Grade calls and saved state. Do not grade product vocabulary.

The base can already follow a required token in the schema. The extra test matters only for a missed conflict or an undetected loss.
Compare unchanged G, a small extension and the outside skill on the same fixtures, model and permissions.
A new publishing skill duplicates G. A fork needs maintenance for both the service and its query helper.
The outside skill adds a long report workflow and possible access to issue data. Measure tokens, calls and time before adoption.
Keep the existing workflow unless the comparison proves better preservation without extra reads or writes.
Repeat documentation, composer and trigger cases that load G. No installation or model run took place.

## Limits

The [client table](https://github.com/atlassian/atlassian-mcp-server/blob/e7b96a35085bcfcf1f7e62368b2069caee492fa4/README.md#L115-L118) names both Claude Code and Codex.
That table documents connectivity. It does not show equal behavior in the two clients.
No server call, helper run, update or recovery test took place. A fresh token alone cannot prove that media survived.

## Corrections of December 24, 2026

- The candidate: the page shows it as open, and it says that no model run took place. The tests ran after the review, on a mock service. In 20 runs, the changed guide read the saved revision in all nine updates, and the original in none.
- The change shipped with [pull request #477](https://github.com/Vasar007/vasar-plugins-marketplace/pull/477) in [release 8.1.2](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v8.1.2) on December 13, 2026. The skill `create-documentation` now stops on a conflict and compares the saved page with the requested edit. No live page was tested. See [[Research-Run-Report]], section Guide updates after isolation.

## Related

The [version guide](https://github.com/atlassian/atlassian-mcp-server/blob/e7b96a35085bcfcf1f7e62368b2069caee492fa4/skills/README.md#L38-L53) describes the version 2 read and update contract.
