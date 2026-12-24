# Three posts on HTML pages made by an agent

Read on December 24, 2026. All three sources are by Thariq Shihipar of the Claude Code team.

- [Using Claude Code: The Unreasonable Effectiveness of HTML](https://x.com/trq212/status/2052809885763747935), an X article of 2026-05-08.
- [The blog version](https://claude.dev/blog/using-claude-code-the-unreasonable-effectiveness-of-html/) of 2026-05-20, with [a gallery](https://thariqs.github.io/html-effectiveness/) of 31 example pages. Its [repository](https://github.com/ThariqS/html-effectiveness/tree/1787245d94aa680edf18b52027e3f859032776ba) has the Apache 2.0 license.
- [Making Playgrounds using Claude Code](https://x.com/trq212/status/2017024445244924382), an X article of 2026-01-29, with five videos. [[Research-Anthropic-Playground]] covers the plugin itself.

The author asks Claude for HTML pages in place of long Markdown files. His reasons are richer content, easier reading, easier sharing and controls on the page. The blog version is the same article with calmer wording. It adds one answer on plans. It drops the answers on slow output and on noisy diffs, so the X article is the more complete source.

## What was useful

The article says that a page can adapt to the screen of the reader. We tested our own starter CSS for that. It failed.

We built a small review page from the CSS of the skill `create-html-artifact`. Then we measured it in Chrome in a frame of 390 pixels, the width of a phone.

| Version | Width of the page | Width of the code column |
| --- | --- | --- |
| Starter CSS before the change | 479 pixels, with a cut note | 103 to 176 pixels |
| With a rule for narrow screens | 390 pixels | 319 pixels |

Then we asked two models for real pages. With no earlier page, Opus repaired the CSS by itself in most runs. With an old page as the template, both models copied its fixed columns, because the skill said to copy the layout exactly.

We changed that line and the starter CSS in [pull request 538](https://github.com/Vasar007/vasar-plugins-marketplace/pull/538), release 9.6.3. The table counts the pages of the last comparison that fit 390 pixels.

| Request | Opus before | Opus after | Sonnet before | Sonnet after |
| --- | ---: | ---: | ---: | ---: |
| Review with no template | 3 of 3 | 3 of 3 | 0 of 3 | 3 of 3 |
| Review with an old page as template | 0 of 3 | 3 of 3 | 0 of 3 | 3 of 3 |
| Weekly report with an old page as template | 0 of 3 | 3 of 3 | 0 of 3 | 3 of 3 |

In an earlier comparison, the weekly report fit in 5 of 7 runs on Opus before the change. So the gain of that request varies.

The other useful idea is the return path. A page with choices ends with a button that copies the result as text for the agent. The pages that we examined already do this without a rule in the skill.

Copy the idea, not the code of the gallery. Its 14 pages with a copy button can say "Copied" after a failed copy. They do not read the result of the fallback call. Show the text on the page, so that the reader can copy it by hand.

## Decision

Line numbers are from commit [`c8005421`](https://github.com/Vasar007/vasar-plugins-marketplace/tree/c8005421). `S/` is `essentials/dev-essentials/skills/`, and `H/` is `S/create-html-artifact/`.

| Points | Verdict | Place or reason |
| --- | --- | --- |
| A page that adapts to a phone | Changed in 9.6.3 | `H/SKILL.md:23` and `H/references/css-components.md:93` copied fixed columns |
| Tables, drawings, code and diagrams in one file | Already there | `H/SKILL.md:40` to `:48` |
| A plan as a page, with mockups and data flow | Already there | `H/references/recipes.md:5` to `:16` |
| Several linked pages for one task | Already there | `H/SKILL.md:22` |
| A review page with the diff, notes and severity colors | Already there | `H/references/recipes.md:28`, and the command `help-review-pr` |
| A page that explains one feature | Already there | `H/SKILL.md:40` and `H/references/code-flow-map.md` |
| One style for each later page | Already there | `H/SKILL.md:23` reuses the last page of the series |
| A pass that looks for unknown risks before the work | Already there | The command `audit-plan` |
| Controls and a button that copies the result, editors for one job | No change | Recent pages do this without a rule |
| A plan sorted by what the reader will probably change | No change | The plan recipe puts open questions last. Nobody reported a problem with it yet |
| A page for each pull request, a quiz before the merge, a log of deviations | No change | The pull request text, the reading depth in `help-review-pr` and the final report do these jobs |
| A board that sorts tickets by drag | No change | The example has no route for a keyboard or a touch screen |
| Comments on the nodes of a drawing or on the lines of a text | No change | The chat and the pull request do this job |
| Sharing by a link | No change | `H/SKILL.md:13` covers local files and skips hosted pages |

## Limits

The author gives no data for two claims: that people read a page more often, and that HTML takes two to four times longer. We found no other source for them.

We read the text and the pictures of the articles, and one frame for each four seconds of the videos. We did not listen to the sound. We read the code of the gallery in part and did not use its pages in a browser. The phone test ran in Chrome on a PC, not on a real phone.
