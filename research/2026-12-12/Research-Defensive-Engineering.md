# Defensive engineering and code review

A review comment on deleted code needs the old file. The current command tries to read that file in the new revision.
The next test uses mock comments. The comparison found no reason to install another reviewer. (state on 2026-12-24: the test ran, fix in 8.1.3)

- [Sources](#sources) gives the revisions, rights and scope.
- [What was useful](#what-was-useful) shows the mismatch on a real change.
- [What the marketplace already does](#what-the-marketplace-already-does) compares the review rules.
- [What did not fit](#what-did-not-fit) covers costs and differences between tools.
- [State of the candidate](#state-of-the-candidate) gives a test and the limits of the evidence.
- [Corrections of December 24, 2026](#corrections-of-december-24-2026): the result of the test.

## Sources

The comparison ran on December 12, 2026. It used [the marketplace at 7d90166](https://github.com/Vasar007/vasar-plugins-marketplace/tree/7d901666ac70ecc26060c3124479aa1d9cded266).
It covered general review methods, tests of a fix and the handling of comments. It excluded specialist security techniques.

[Trail of Bits](https://github.com/trailofbits/skills/tree/c8b882174a4a67ef0ff56ea9eb1f02fd62e764e5) groups its tools in separate plugins.
This revision dates from December 10. Its [license](https://github.com/trailofbits/skills/blob/c8b882174a4a67ef0ff56ea9eb1f02fd62e764e5/LICENSE) is CC BY-SA 4.0.
[Sentry](https://github.com/getsentry/skills/tree/c6bfe453920f579a497019f3b03e8adbf182c32d) groups skills and agents in one plugin.
This revision dates from December 11. Its [root license](https://github.com/getsentry/skills/blob/c6bfe453920f579a497019f3b03e8adbf182c32d/LICENSE) is Apache 2.0.
Its [security review references](https://github.com/getsentry/skills/blob/c6bfe453920f579a497019f3b03e8adbf182c32d/skills/security-review/LICENSE) credit OWASP under CC BY-SA 4.0.
The Django access skill also credits OWASP. The proposal uses the GitHub contract. It copies no material from either collection.

## What was useful

[Review Walkthrough 1.2.3](https://github.com/trailofbits/skills/blob/c8b882174a4a67ef0ff56ea9eb1f02fd62e764e5/plugins/review-walkthrough/skills/review-walkthrough/SKILL.md#L77-L82) distinguishes the two sides of a change.
Its [renderer](https://github.com/trailofbits/skills/blob/c8b882174a4a67ef0ff56ea9eb1f02fd62e764e5/plugins/review-walkthrough/skills/review-walkthrough/scripts/render_walkthrough.py#L88-L118) rejects a line range outside one block of the patch.
Its [tests](https://github.com/trailofbits/skills/blob/c8b882174a4a67ef0ff56ea9eb1f02fd62e764e5/plugins/review-walkthrough/tests/test_render_walkthrough.py#L119-L158) distinguish old and new lines with the same number.

The [review command](https://github.com/Vasar007/vasar-plugins-marketplace/blob/7d901666ac70ecc26060c3124479aa1d9cded266/essentials/dev-essentials/commands/help-review-pr.md#L142-L180) uses the right side for ranges and reads the head file.
[GitHub](https://docs.github.com/en/rest/pulls/comments#create-a-review-comment-for-a-pull-request) uses the left side for deletions.
For example, [a change in this repository](https://github.com/Vasar007/vasar-plugins-marketplace/commit/095450e) removed all 111 lines of a command.
Git can read the original path in the parent commit. The path no longer exists in the new commit.

## What the marketplace already does

| Source method | Current behavior under `essentials/dev-essentials/` |
| --- | --- |
| Trail of Bits ranks risk by impact. | `commands/help-review-pr.md:83–89` shows readers where to start. |
| Independent reviewers inspect the same diff. | `skills/review-loop/SKILL.md:153` assigns reviewers separate areas of focus. |
| A failed review cannot count as clean. | `skills/review-loop/SKILL.md:334–336` distinguishes a missing report from success. |
| A useful test detects a real change. | `skills/engineering-discipline/SKILL.md:147–156` requires proof that the test can fail. |
| Sentry compares changes with the product design and its tests. | `skills/review-loop/references/reviewer-briefs.md:127–135` covers behavior, contracts, performance and tests. |
| Sentry simplifies recent changes and preserves behavior. | `skills/feature-pipeline/stages/simplifier.md:22–41,72–74` restricts edits and keeps tests intact. |
| Sentry distinguishes build delays from human approval. | `skills/merge-pr/SKILL.md:27–42` separates the results. |

## What did not fit

A second review loop adds another set of stop rules. Sentry also expects a specific team for the review queue.
The current command already makes an HTML report. The outside walkthrough copies the entire patch into the report and exports a shell command for comments.
It adds a renderer, local copies, uv and Python. Its Claude Code and Codex files describe explicit use. The comparison did not test either installation.

## State of the candidate

Keep `help-review-pr` and use the old file for a deletion. Keep additions on the new side.
Test both versions with the same mock pull request. Ask for a range on two removed lines, then repeat with a plain request to post the findings.
Compare the file, line, side and count in the mock calls. A comment on a new line must still work.

The file lookup failed in the real diff. No live review comment or model test ran. (corrected on 2026-12-24, see below)
The current result gives no measure of how often the command fails or how much the proposed change helps.

## Corrections of December 24, 2026

- The test: the page says that no model test ran. It ran on December 13, 2026, with a mock server. All 12 first comments used the correct lines, but some runs read the later base branch. [Release 8.1.3](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v8.1.3) reads deleted lines at the merge base ([pull request #482](https://github.com/Vasar007/vasar-plugins-marketplace/pull/482)). No live post was tested.
