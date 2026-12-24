# Research on Pixelcraft and the review of a working page

On December 12, 2026, I read [Pixelcraft by voyager67](https://github.com/voyager67/Pixelcraft/tree/4ce391ab8fdff73a2bdf0027789b0072c5e2d634) at commit `4ce391a` of November 5.
The question was how to test the result of `create-html-artifact` in `dev-essentials`.

## What the source is

The repository has 51 skills for the review and repair of existing interfaces.
Its [workflows](https://github.com/voyager67/Pixelcraft/blob/4ce391ab8fdff73a2bdf0027789b0072c5e2d634/docs/WORKFLOWS.md) combine a general review with specific repairs for forms, charts, layout and other parts of a page.
The installer targets Codex. The source gives no Claude Code installer. I tested neither client.

The [license](https://github.com/voyager67/Pixelcraft/blob/4ce391ab8fdff73a2bdf0027789b0072c5e2d634/LICENSE) permits copies and adaptations of original material under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/legalcode.en) for noncommercial purposes only.
The [notice](https://github.com/voyager67/Pixelcraft/blob/4ce391ab8fdff73a2bdf0027789b0072c5e2d634/THIRD_PARTY_NOTICES.md) identifies material from Unslop by Damir Sokolovsky in `unslop-ui` under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/legalcode.en).
Keep credit, source, notices and license links. Mark changes. Do not copy the collection into an MIT project under MIT terms.

## What was useful

[Visual Regression Guard](https://github.com/voyager67/Pixelcraft/blob/4ce391ab8fdff73a2bdf0027789b0072c5e2d634/skills/visual-regression-guard/SKILL.md) compares views under controlled conditions.
[Interaction State Repair](https://github.com/voyager67/Pixelcraft/blob/4ce391ab8fdff73a2bdf0027789b0072c5e2d634/skills/interaction-state-repair/SKILL.md) asks what each action does.
Together they suggest a test that a picture of an empty page cannot pass.

For example, enter a long note, enlarge the field and select a choice.
At the same screen width, make sure that the field keeps its text and size.
Compare the page with zero, two and six answers out of six.
Can a reader tell how much remains without the colors?
Repeat at a narrow width, with each theme that the page offers.
A script can compare dimensions and values. A reader can judge which labels belong to each question.

## What did not fit

A set of style repairs gives no proof that an interactive page works.
The skills cover spacing, status and forms. They leave the exact field and progress tests to the author.
The repository tests skill structure and scans files for secrets. It gives no result of a trial on this task.
A full installation adds many ways to start similar reviews. No measured gain justifies that cost here.

## Candidate and state

[The current skill](https://github.com/Vasar007/vasar-plugins-marketplace/blob/7d901666ac70ecc26060c3124479aa1d9cded266/essentials/dev-essentials/skills/create-html-artifact/SKILL.md#L66-L76) leaves the visual test to the reader.
Test a short review of a safe local page with sample data before delivery (state on 2026-12-24: tested, no change).
If the agent cannot use a browser, it must name the parts that it did not test.
Compare the same page and tools with and without the step.
If the result stays the same, drop the step.

## Corrections of December 24, 2026

- The form test: the page shows it as open. It ran on December 12 and 13, 2026. All four forms of the matched runs kept the note, its size and the count of answers, so the skill got no step for forms.
- For illustrated guides, [pull request #485](https://github.com/Vasar007/vasar-plugins-marketplace/pull/485) gave [release 8.2.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v8.2.0) tests of the saved page. See [[Research-Run-Report]], section Illustrated guides in the HTML skill.
