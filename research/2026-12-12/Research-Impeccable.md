# Research on Impeccable and interactive HTML pages

On December 12, 2026 the study compared [Impeccable](https://impeccable.style/) by Paul Bakaus with `create-html-artifact` in `dev-essentials` 7.0.0.
The read used [commit d5d8b75](https://github.com/pbakaus/impeccable/tree/d5d8b7526ed8818e8715ae446ed60dc3d949c900), skill 4.13.8 and engine 0.1.42.
The proposed test covers a page after a user action (state on 2026-12-24: the base passed, no change). No installation or eval ran.

## What the source is

The [guide](https://impeccable.style/docs/) describes a design skill for several clients.
It has 24 command entries, one of them an old name for new work. The project credits Anthropic's `frontend-design`.
The [Apache license](https://github.com/pbakaus/impeccable/blob/d5d8b7526ed8818e8715ae446ed60dc3d949c900/LICENSE) permits changes and distribution under its terms.
A copy needs the license, marks on changed files and the applicable notices and credits.
[NOTICE.md](https://github.com/pbakaus/impeccable/blob/d5d8b7526ed8818e8715ae446ed60dc3d949c900/NOTICE.md) lists separate terms for platform references, fonts and consent code.
The proposal uses original examples.

## What was useful

- [Layout](https://github.com/pbakaus/impeccable/blob/d5d8b7526ed8818e8715ae446ed60dc3d949c900/skill/reference/layout.md#L17-L31) asks whether nearby controls belong together. A test of padding inside each box can miss two groups that touch.
- [Polish](https://github.com/pbakaus/impeccable/blob/d5d8b7526ed8818e8715ae446ed60dc3d949c900/skill/reference/polish.md#L27-L41) puts broken actions first. It tries the whole task again after the fix.
- [Adapt](https://github.com/pbakaus/impeccable/blob/d5d8b7526ed8818e8715ae446ed60dc3d949c900/skill/reference/adapt.md#L191-L195) separates a narrow screenshot from evidence of touch input.
- [Color](https://github.com/pbakaus/impeccable/blob/d5d8b7526ed8818e8715ae446ed60dc3d949c900/skill/reference/colorize.md#L46-L73) gives a second cue for state and tests the themes.

## What did not fit

A visual score can hide a lost answer. An image of a proposed page cannot test an input.
The [visualize reference](https://github.com/pbakaus/impeccable/blob/d5d8b7526ed8818e8715ae446ed60dc3d949c900/skill/reference/visualize.md) deals with image proposals and assets.
It gives no method to select a chart for a question.

The project includes skills for Claude Code and Codex CLI. Its [installation notes](https://github.com/pbakaus/impeccable/blob/d5d8b7526ed8818e8715ae446ed60dc3d949c900/README.md#installation) describe a separate engine.
An install can also add hooks. Review the launcher, telemetry and report storage before an isolated trial.
An optional trial keeps upstream maintenance with its authors. A local copy of the full system needs a second set of updates.

## Candidate

The [HTML skill at the base](https://github.com/Vasar007/vasar-plugins-marketplace/blob/7d901666ac70ecc26060c3124479aa1d9cded266/essentials/dev-essentials/skills/create-html-artifact/SKILL.md#L66-L76) leaves the full visual test to the user.
Try one extra step for a local file that takes input. With a permitted browser, use realistic sample data and try the primary action.
If the browser is missing, report which actions remain untested.

For example, start on question two with zero answers. Enlarge the comment field, enter text and select an answer twice.
The field must keep its height and text. The count must show one answer. A reader must distinguish zero, partial and complete progress in both themes.
On a narrow screen, open the detail section and trace the effect of an answer. If a label hides the arrow, fail the result.

Compare the current skill, the small change and an isolated Impeccable trial with the same page, tools and model.
Grade the file and observe the interaction. Record setup effort, missing steps and cost. If the current skill already passes, drop the change. (state on 2026-12-24: it passed)
This source review gives no measured winner.

## Corrections of December 24, 2026

- The form test: the page shows it as open. It ran on December 12 and 13, 2026. All four forms of the matched runs kept the note, its size and the count of answers, so the skill got no step for forms.
- For illustrated guides, [pull request #485](https://github.com/Vasar007/vasar-plugins-marketplace/pull/485) gave [release 8.2.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v8.2.0) tests of the saved page. See [[Research-Run-Report]], section Illustrated guides in the HTML skill.
- No isolated trial of Impeccable ran.
