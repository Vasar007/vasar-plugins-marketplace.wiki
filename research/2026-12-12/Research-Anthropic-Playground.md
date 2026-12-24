# Research on Anthropic Playground, Frontend Design and Project Artifact

A live preview can show the effect of a choice. A copied prompt cannot prove that the page saved the choice.

## TLDR

- [Source and scope](#what-the-source-is)
- [Point table](#point-table)
- [Candidates](#candidates)
- [Limits](#what-the-read-cannot-prove)
- [Corrections](#corrections-of-december-24-2026)
- [Related](#related)

## What the source is

I read [the official catalog](https://github.com/anthropics/claude-plugins-official/tree/c976f697a0dd0ea98e9836908c6954f490674239/plugins) on December 12, 2026. The commit dates from December 11. The catalog lists `frontend-design`, `playground` and `project-artifact` at lines 1596, 2888 and 2986. Frontend Design has version 1.1.1. The other two have no version in their plugin manifests. I used the commit.

I read the three entries and inspected the six template paths under `plugins/playground/skills/playground/templates/`. The frontend entry and the [example](https://github.com/anthropics/skills/tree/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/frontend-design) match byte for byte in the two Git repositories.

All three plugin folders have an Apache 2.0 LICENSE. [Apache 2.0, section 4](https://www.apache.org/licenses/LICENSE-2.0) permits a copy and edits. Keep the license and relevant notices. Mark changes and carry over applicable NOTICE credits. Keep these terms with the files in an MIT project. Use original examples here. In Codex test just the Playground folder with its templates. Its preview needs no server.

[Project Artifact](https://claude.com/marketplace/plugins/project-artifact) targets a hosted project status page. Its entry, `swe.md` and `template.html` live in `plugins/project-artifact/skills/project-artifact/`. I inspected the update steps, numbering, theme, state and tab switcher. I found no equivalent Codex host contract. Keep its remote and persistent operations out of a local trial.

## Point table

Local paths start at `essentials/dev-essentials/skills/` on [the base](https://github.com/Vasar007/vasar-plugins-marketplace/tree/7d901666ac70ecc26060c3124479aa1d9cded266/essentials/dev-essentials/skills). H means `create-html-artifact/SKILL.md`. D means `create-documentation/references/visuals.md`.

| Point | Verdict | Place or reason |
| --- | --- | --- |
| Plan and critique the visual design, frontend-design lines 47 to 59. | no change | Count this once in the study of the example collection. |
| Choose a layout from the type of exploration, playground lines 16 to 24. | no change | The user needs a guide for a task, with no preset gallery. |
| Tune a style with design-playground or build a query in data-explorer. | no change | Neither tests the stored state after a choice. |
| Edit nodes and relationships in concept-map. | no change | An editable edge can imply a cause without evidence. |
| Read a diff with line comments in diff-review. | already there | H:36-39 and references/recipes.md:18-25 cover annotated reviews. |
| Accept or reject suggestions in document-critique. | no change | A copied response gives no lock or recovery after a failed save. |
| Filter layers and zoom in code-map, lines 31 to 43. Lines 128 to 137 ask for real imports and calls. | no change | Keep the existing source contract. A guide needs proof per link without an edge quota. |
| Show a change immediately in a connected view, playground lines 28 to 39. | candidate | H:40 gives a static mockup. A list of names hides what a choice changes. (state on 2026-12-24: closed, no rule in the skill) |
| Always emit a prompt with the changes and a copy button. | no change | The reader needs the result of the choice. A draft can stay local. |
| Use a single state object, lines 36 to 46. | no change | Scope the state to each player. Shared indexes can move both timelines. |
| Use dark mode, named presets and a default selection. | no change | A suggestion is distinct from a recorded answer. Test both themes. |
| Open the file with a shell command, line 25. | no change | Use only the viewer that the host allows. Opening a page proves no interaction. |
| Inline all assets for a disconnected preview. | no change | Apply only for a strict offline request. H:17-19 permits two CDN scripts for ordinary reports. |
| Omit empty tabs and keep the next action visible, project-artifact lines 43 to 58 and 204 to 217. | already there | H:30,47 adapts the sections and includes a recommendation. Test discoverability separately. |
| Contain wide content and inspect clipping, lines 69 to 76. | candidate | H:76 leaves visual testing to the reader. Test the final file before delivery. (state on 2026-12-24: shipped for guides only) |
| Track the URL and configuration in a plugin directory, lines 95 to 115. | no change | A machine-local record alone cannot support a handoff between hosts. |
| Store a dated snapshot and edit the prior page, lines 137 to 156. | no change | A local update needs the previous source. Hidden JSON can expose extra fields. |
| Mark stale rows, name inferences and escape text, lines 158 to 176. | no change | Use these as negative controls. Test a failed refresh and an unsafe label. |
| Publish again at the saved URL after a fresh read, lines 78 to 107. | no change | A draft must make no remote writes. A URL alone gives no authority. |
| Use inline SVG with a text alternative, lines 227 to 232. | already there | D:35 requires the same facts in text. Keep SVG for the offline variant. |
| Encode dependencies with stage numbers and skip the graph, swe.md lines 8 to 10. | no change | Stage order cannot show which choice affects one of two independent paths. |

## Candidates

In a guide for a choice, draw the effect of the current selection. Ask which step changes. Fail a page that changes only the button color. The risk is a false link between independent paths. Open the longest label in a narrow view. Reject clipping or page overflow.

The comparison starts with the existing HTML author. No result shows a gain yet. (state on 2026-12-24: the comparison ran, see below)

## What the read cannot prove

The repository scan found no general skill named `visualization`. I excluded industrial dashboards and product design in manufacturing. Other plugin families and template implementation details outside these interactions had no full audit. The catalog and the three entries give no result for the two timers, a real keyboard or a Codex run. A single state object can also work with separate keys.

## Corrections of December 24, 2026

- The comparison: the page shows it as open. It ran on December 13, 2026, with the existing HTML author. After it, [pull request #485](https://github.com/Vasar007/vasar-plugins-marketplace/pull/485) gave [release 8.2.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v8.2.0) a reference for illustrated guides. It asks for a test of clipped labels in a narrow view.
- The effect of a choice: no general rule for it went into the skill. No outside plugin ran in the comparison. See [[Research-Run-Report]].

## Related

- [Claude Code skills](https://code.claude.com/docs/en/skills) covers plugin names and support files.
- [Codex skills](https://developers.openai.com/codex/skills/) covers skill folders, discovery and the installer.
