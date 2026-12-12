# Research on Anthropic data and design tools

The chart guide helps with measurements. The dashboard example needs the network on first use. Neither tool proves a path between actions.

## TLDR

- [Source and scope](#what-the-source-is)
- [Point table](#point-table)
- [Candidates](#candidates)
- [Limits](#what-the-read-cannot-prove)
- [Related](#related)

## What the source is

I read [Anthropic Knowledge Work Plugins](https://github.com/anthropics/knowledge-work-plugins/tree/ac1fedc80c3113d3e2dee55b7c5a17ff887d0c25) on December 12, 2026. The commit dates from December 8. This is a separate repository from the examples and the official plugin catalog. The README names Cowork and Claude Code and warns that the project gives little attention to pull requests.

The root LICENSE and `data/LICENSE` give Apache 2.0. The design folder uses the root terms. [Apache 2.0, section 4](https://www.apache.org/licenses/LICENSE-2.0) permits a copy and edits. Keep the license and relevant notices. Mark changes and carry over applicable NOTICE credits. Keep these terms with the files in an MIT project. Use original examples here. The data plugin is 1.1.0. The design plugin is 1.2.0. Their MCP files list outside services for data, design and team work. For a text comparison in Codex, use local data and the instructions. A live create-viz trial needs Python, pandas and plotting libraries. The dashboard template requests remote scripts. If the skill cites CONNECTORS.md, keep it.

I read the chart workflow and inspected the chart guide and dashboard patterns under `data/skills/`. I read both review entries in `design/skills/`. I screened the other jobs. Data covers analysis, context extraction, exploration, SQL, statistics, validation and query writing. Design covers handoff, design systems, research synthesis, user studies and interface text. I did not audit those jobs or unrelated business plugins.

## Point table

Local paths start at `essentials/dev-essentials/skills/` on [the base](https://github.com/Vasar007/vasar-plugins-marketplace/tree/7d901666ac70ecc26060c3124479aa1d9cded266/essentials/dev-essentials/skills). H means `create-html-artifact/SKILL.md`. D means `create-documentation/references/visuals.md`.

| Point | Verdict | Place or reason |
| --- | --- | --- |
| Pick a chart from the question, data-visualization lines 11 to 37. | no change | Line 26 and create-viz:57 suggest a Sankey diagram for flow. Reject invented weights for unrelated actions. |
| Use Python for a static chart or Plotly for exploration, create-viz steps 1 to 4. | no change | A single page about decision paths needs neither tool. |
| Query a connected warehouse. | no change | A provided data set is enough. Never grant warehouse access for this test. |
| Show the code and image, create-viz step 6. | no change | An image alone loses filters. Retain the editable source for any update. |
| Label axes and units and align comparison scales, data-visualization lines 267 to 273. | no change | Keep as controls for the chart test. No evidence of a current defect. |
| Keep an explicit zero for bars and show uncertainty. | no change | A missing day is unknown. A control case can detect an invented zero. |
| Give a date, source and descriptive title. | no change | A chart of past counts cannot establish a lasting rule. |
| Offer a table or text alternative, lines 281 to 304. | already there | D:35 already asks for the facts in text. |
| Add patterns or direct labels to color. | no change | Useful for progress too. A progress count already tests this need. |
| Use embedded data and a page with no server. | already there | H:17-20 covers local output. |
| Keep filters and all views in sync, build-dashboard lines 93 to 102. | no change | A shared filter fits related plots. Two independent processes need separate controls. |
| Use the dashboard template for offline output. | no change | Lines 140 to 141 import two outside scripts. A cold browser can lack both. |
| Aggregate large data sets before embedding them. | no change | No large input in this case. A missed exception can change a decision. |
| Review first impression and reading order in design-critique lines 27 to 49. | no change | Use a blind task test. A first impression alone misses a click defect. |
| Use a screenshot or a design file as input. | no change | A useful view of spacing cannot prove input retention. |
| Rank findings and suggest a remedy. | no change | Keep review in the existing workflow. |
| Use keyboard, screen reader and zoom in accessibility-review. | no change | Use these as evidence where available. Never infer a screen reader pass from the HTML. |
| Use the quick list as an AA certificate. | no change | The list includes 2.5.5 under a WCAG 2.1 AA heading. That criterion is AAA and has exceptions. |

## Candidates

No separate candidate. Use two print batches as a control. The first has 24 sheets and three rejects. The second has 15 sheets and no reject count. Reject a false zero or an invented trend in waste. Test with an empty browser cache and no network.

The read gives no reason for an install. No trial ran.

## What the read cannot prove

The [W3C explanation](https://www.w3.org/WAI/WCAG21/Understanding/target-size.html) gives the level and exceptions. I did not measure the scan rate in the skill, the generated chart accuracy or the behavior of a connected account. I inspected the dashboard code as data. I did not run it or audit each CSS or plotting example.

## Related

- [Claude Code skills](https://code.claude.com/docs/en/skills) covers plugin names and support files.
- [Codex skills](https://developers.openai.com/codex/skills/) covers skill folders, discovery and the installer.
