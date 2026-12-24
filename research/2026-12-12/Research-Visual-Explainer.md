# Research on Visual Explainer

The player keeps each timeline separate. Its local render command skips the browser test for a plan. Test the final page independently.

## TLDR

- [Source and scope](#what-the-source-is)
- [Point table](#point-table)
- [Candidates](#candidates)
- [Limits](#what-the-read-cannot-prove)
- [Corrections](#corrections-of-december-24-2026)
- [Related](#related)

## What the source is

I read [Nico Bailon's Visual Explainer](https://github.com/nicobailon/visual-explainer/tree/916b21212eac7ed002d00ef5dd12695099775521) on December 12, 2026. The commit dates from November 25. Version 0.16.0 has an MIT license, copyright 2025 Nico Bailon. The vendored Pele code has its own MIT notice, copyright 2026 kepano. Keep the applicable copyright and permission text with any substantial copy. I propose a new test with original data.

Paths below start in `plugins/visual-explainer/`. The skill provides a kit for HTML. Five commands compare options, review a diff, test facts, make slides and make video. The others draw a plan or diagram, review a plan, recap a project and trace a state machine. See `commands/*.md`. The repository also has a Pi extension, a local MCP server and separate exporters.

The README lists a Claude Code marketplace and a Codex folder copy. The plugin places SKILL.md at its root. Test discovery and relative paths in each client. Rendering uses Node. The browser test needs Playwright Core and a browser. The MCP path can write local pages. It limits model execution at `mcp/server.mjs:280`. Do not enable it to read untrusted files.

## Point table

Local paths start at `essentials/dev-essentials/skills/` on [the base](https://github.com/Vasar007/vasar-plugins-marketplace/tree/7d901666ac70ecc26060c3124479aa1d9cded266/essentials/dev-essentials/skills). H means `create-html-artifact/SKILL.md`. D means `create-documentation/references/visuals.md`.

| Point | Verdict | Place or reason |
| --- | --- | --- |
| Keep figures tied to one claim, SKILL.md:28. | already there | D:18,31 already gives that rule. |
| Make every large table into a page, line 21. | no change | A user can ask for text only. It also competes with H:4. |
| Draw every number and open every guide with a picture, lines 30 to 35. | no change | A lookup table or warning can answer the question first. |
| Give each edge a verb and ground the event in a cause, references/motion.md:18. | candidate | H:41 lacks an evidence rule for a guide outside a code map. (state on 2026-12-24: shipped in 8.2.0) |
| Cite a state transition in source code. | already there | create-html-artifact/references/code-flow-map.md:12-24 already covers a code map. |
| Import a reducer and explore all events, commands/state-machine.md. | no change | Executing arbitrary project code is outside a page task. |
| Draw the same view at two times, references/diagrams.md:74-80. | no change | Useful trial format. Never infer a causal link from a date. |
| Use custom flow tags, local CSS and a node renderer, SKILL.md:17-19. | no change | This ties the source to a build step. |
| Store the source next to the page, kit/render.mjs:226-238. | no change | Keep local inputs with the task. Avoid a second source for a plain HTML file. |
| Link the summary and detail rows. | already there | H:36,68 defines the link test. |
| Mark each guess and give a test per claim, references/plans.md:99-104. | no change | Fold this into the edge case. Do not invent a new review format. |
| Only act on explicit decisions, SKILL.md:24. | no change | A guide need not write back any decision. |
| Use fixed geometry and a grid, references/diagrams.md:19-24. | no change | A long translated label still needs measurement. |
| Use a local timer and caption list per figure, kit/kit.js:21-46. | candidate | H:38-47 has no replay test for independent timelines. (state on 2026-12-24: closed, no change) |
| Show the last step first, then replay on demand. | no change | A teaching example can need the first step first. Preserve the requested start. |
| Use only color as one of several signals, SKILL.md:33. | no change | Include noncolor states in the player test. |
| Apply the style register and banned typefaces, SKILL.md:69-73. | no change | H:21 preserves an existing series. |
| Use Mermaid only by request. | no change | The pipeline already asks for it. Keep that route. |
| Use linked video and slide exporters. | no change | Neither output preserves an editable note or a local input field. |
| Test the page for overflow, small labels and collisions, kit/look.mjs:43-172. | no change | Include these assertions in the page case. Do not import its thresholds. |
| Assemble a sheet of figures and steps, kit/look.mjs:372-425. | no change | Use the pictures to review labels. Inspect live state for focus and timers. |
| Use the render status as proof of browser coverage. | no change | kit/render.mjs:279 excludes plans. kit/look.mjs:424-446 can report a skip. |
| Assign pages at random for a blind comparison, eval/README.md:3-9 at the root. | no change | Use this trial method. It adds no instruction to a shipped unit. |

## Candidates

Link to a guide reference at H:41. Require a trigger for each link and a named person for a manual action. Two nearby dates can create a false causal link.

Give each sequence its own controls in the same reference. Step one sequence while the other waits. Stop on the last frame and inspect the controls immediately. In the source loop at line 44, the stop branch runs on the tick after the last advance. This is a static observation.

The comparison starts with the existing HTML author. Test the guide and the two timelines separately (state on 2026-12-24: both tests ran).

## What the read cannot prove

I read the skill and command methods, the player loop and relevant parts of the render, inspection, plan, diagram, motion, test and evaluation files. I did not audit the exporters, vendor code, all test fixtures, machine engine, style variants, extension or server in full. No third-party program ran. An isolated trial must prove speed, source safety, discovery and the two clocks. Test the CLI and host paths separately. The MCP path at line 308 uses a different condition.

## Corrections of December 24, 2026

- The guide reference: the page shows it as open. It shipped with [pull request #485](https://github.com/Vasar007/vasar-plugins-marketplace/pull/485) in [release 8.2.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v8.2.0) on December 13, 2026. It traces each arrow to a rule and names the person who decides.
- The two timelines: the page shows this test as open. It closed with no change. All four players of the matched runs kept independent clocks, and one kept running after a click on Back. See [[Research-Run-Report]].

## Related

- [Claude Code skills](https://code.claude.com/docs/en/skills) covers plugin names and support files.
- [Codex skills](https://developers.openai.com/codex/skills/) covers skill folders, discovery and the installer.
