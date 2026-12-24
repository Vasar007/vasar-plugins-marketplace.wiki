# Research on the visual examples in Anthropic Skills

The design skill asks for a visual review. The builder makes it optional. Neither proves that a form still works after a click.

## TLDR

- [Source and scope](#what-the-source-is)
- [Point table](#point-table)
- [Candidates](#candidates)
- [Limits](#what-the-read-cannot-prove)
- [Corrections](#corrections-of-december-24-2026)
- [Related](#related)

## What the source is

I read [Anthropic Skills](https://github.com/anthropics/skills/tree/c82f95bc9d46711013adb11f692bcd915f559ce0) on December 12, 2026. The commit dates from December 4. The catalog labels the collection 1.0.0. It groups the examples under `example-skills`. The README warns that the live product can differ.

The folders under `skills/` give the scope. I compared the design, canvas, web builder, web test and theme instructions. I read the setup and bundle scripts as text. The builder points to [shadcn/ui](https://ui.shadcn.com/docs/components). The testing example has a server helper and examples for files, elements and console logs. The design entry cites The Elements of Typographic Style.

Each of those five skills has an Apache 2.0 LICENSE.txt. [Apache 2.0, section 4](https://www.apache.org/licenses/LICENSE-2.0) permits a copy and edits. Keep the license and relevant notices. Mark changes and carry over applicable NOTICE credits. Keep these terms with the files in an MIT project. Use original examples here. The 27 font notices in `canvas-design/canvas-fonts/` name SIL OFL 1.1. Keep each license and copyright with its fonts and respect reserved names. No asset import.

I screened the other entries by job. They cover art by code, brand style, GIFs, four office file formats, team messages, joint writing, an API, MCP servers, skill creation, courses and reflection. I did not audit those paths. I also sampled two Apache 2.0 entries. The seed buttons in `algorithmic-art/SKILL.md:320-349` change one drawing. The slide workflow in `pptx/SKILL.md:195-197,235-267` inspects every render and repeats the test on edits. Apply this review to frames. Neither example tests two clocks.

## Point table

Local paths start at `essentials/dev-essentials/skills/` on [the base](https://github.com/Vasar007/vasar-plugins-marketplace/tree/7d901666ac70ecc26060c3124479aa1d9cded266/essentials/dev-essentials/skills). H means `create-html-artifact/SKILL.md`. D means `create-documentation/references/visuals.md`.

| Point | Verdict | Place or reason |
| --- | --- | --- |
| Fit content to the task and avoid decorative structure, frontend-design lines 13 to 29. | already there | H:9 leaves the subject to the caller. D:18 excludes decoration. |
| Confirm a missing subject before design. | no change | The source plan supplies it. Do not invent missing facts for a guide. |
| Start with a distinctive image or moment. | no change | An index of tasks can serve a returning reader better. |
| Choose a type scale and line lengths for this audience. | no change | No evidence for a new fixed limit on technical labels. |
| Use numbered labels only for a sequence. | no change | A real order can still hide two unrelated paths. |
| Use motion for feedback and respect reduced motion. | no change | Test this in playback. It needs no separate styling unit. |
| Sketch a palette and layout and compare to another brief, lines 47 to 53. | no change | H:21 requires continuity for a series. |
| Look at the result and inspect spacing on small screens, lines 55 to 59. | candidate | H:66-76 delegates the final visual test to the reader. (state on 2026-12-24: tested, shipped for guides only) |
| Give actions stable names and errors a remedy, lines 63 to 69. | no change | Useful baseline copy. No observed naming failure. |
| Canvas starts with a written design concept and a subtle reference. | no change | A safety condition needs a visible label. |
| Export a refined PNG or PDF with the concept note. | no change | A static poster cannot preserve editable fields or independent controls. |
| Choose from a theme PDF or propose a palette and wait. | no change | A second style choice adds a stop for existing reports. |
| Use React, TypeScript, Vite, Tailwind and component templates for complex state. | no change | The installer changes the toolchain for a small local file. |
| Bundle styles and code into one document. | already there | H:17-20 already gives the file rule with two script exceptions. |
| Show the file first and test later, builder step 5. | no change | The user encounters the defect first. |
| Start servers with a Python helper for a dynamic site. | no change | A local file needs no server. The helper uses a shell at lines 68 to 71. |
| Inspect rendered controls before acting and take screenshots, webapp-testing lines 21 to 32 and 60 to 77. | candidate | Inspect the layout before and after the same action. (state on 2026-12-24: tested, no gap in forms) |
| Wait for a network state to infer readiness. | no change | A completed request says nothing about a delayed form update. |

## Candidates

Test a filled page after a real action where a renderer is available. Cover a long note, the active control and the space between groups. Report any missing render. Use a tool to compare field bounds and values. Let a reader judge grouping. An empty screenshot can pass while a tap shrinks the field.

The form test belongs to the comparison of the existing HTML author. No result shows a gain yet. (state on 2026-12-24: the test ran, no change for forms)

## What the read cannot prove

I found no entry named `visualization` or `dataviz` in the skill tree. The design text and the official frontend plugin match byte for byte. Test one. Claude Code has the example pack. A Codex skill folder needs its own support files. No trial proves parity. The setup script can install pnpm globally at lines 33 to 37. The bundle script removes old outputs at lines 34 to 36. I did not run them, audit the compressed component code or test a browser.

## Corrections of December 24, 2026

- The form test: the page shows it as open. It ran on December 12 and 13, 2026. All four forms of the matched runs kept the note, its size and the count of answers, so the skill got no step for forms.
- For illustrated guides, [pull request #485](https://github.com/Vasar007/vasar-plugins-marketplace/pull/485) gave [release 8.2.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v8.2.0) tests of the saved page. See [[Research-Run-Report]], section Illustrated guides in the HTML skill.

## Related

- [Claude Code skills](https://code.claude.com/docs/en/skills) covers plugin names and support files.
- [Codex skills](https://developers.openai.com/codex/skills/) covers skill folders, discovery and the installer.
