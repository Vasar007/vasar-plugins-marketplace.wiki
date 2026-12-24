# Coding beyond the code

[Video by Theo](https://www.youtube.com/watch?v=GtJKFhztgdM), November 9, 2026, and a [clip from it](https://x.com/sin4ch/status/2120076856833753568). Read on December 23, 2026.

The video is about the upkeep around the code: docs, examples, tests and CI. For the traffic report and the context budget of T3 Code, see [[Research-T3-Code-Transfer-And-Context-Budgets]].

## What was useful

In one story, a pull request was bad. The engineer who found it did not only fix the pull request. The next question was why it happened. The cause was in the docs and in code examples that taught the mistake, and both got a correction.

## Decision

Line numbers are from commit [`6eaa32b5`](https://github.com/Vasar007/vasar-plugins-marketplace/tree/6eaa32b5). `S/` is `essentials/dev-essentials/skills/`.

| Point | Verdict | Place or reason |
| --- | --- | --- |
| Correct the text or the example that taught the mistake | Candidate | Rule 9 in `S/engineering-discipline/SKILL.md:92` covers a repeated mistake, but not its source (state on 2026-12-24: closed, no change needed) |
| Ask the thread that wrote a bad test why it did so | No change | The answer of a model about its reasons is a guess. Look for the text that it read |
| Delete tests that find nothing | Already there | `S/engineering-discipline/SKILL.md:79` |
| A ceiling in CI | No change | Already a candidate on the page about T3 Code |

The candidate is one sentence in Rule 9: "If an instruction, a document, or an example in the repository taught the mistake, name its `path:line` and propose to correct it too." It needs a test first. If the model already does this without the sentence, we drop it. (state on 2026-12-24: tested and dropped)

## Limits

Theo removed 258,735 lines of tests in one pull request, and four tests came back. The video reports no regressions, and we did not test that. We read the captions and samples of the frames.

## Corrections of December 24, 2026

- The candidate for Rule 9: the page reads it as open. We tested it on December 23, 2026. Without the new sentence, the model corrected the misleading guide in 3 of 3 runs, so we dropped the candidate.
