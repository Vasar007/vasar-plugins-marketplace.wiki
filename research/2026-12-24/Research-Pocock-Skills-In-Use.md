# Research: the Pocock skills in real use

Matt Pocock published a [video of 70 minutes](https://x.com/mattpocockuk/status/2123098316867051991) on November 18, 2026. The [same recording](https://www.youtube.com/watch?v=jVBlkOF8sHk) is on YouTube. He builds a feature with his public skills and calls it a pull request of 21,000 lines. We read the captions in full and about 25 frames.

We also read [`mattpocock/skills`](https://github.com/mattpocock/skills) at commit `688f28b1` of December 23, 2026 (MIT license). [[Research-Skills-Of-One-Engineer]] covers the older state of that repository. This page covers only the video and the later changes.

## What was useful

The author reviews the code of his agents and leaves 12 comments. He starts the merge in the background. Then the skill `retro` reads the session logs and the comments. It finds one cause for all 12: no written standard covers his points, and the old code shows the opposite.

The retro proposes a lint rule for most comments. A new rule starts at the present count of violations, and the count can only go down. For points that no tool can decide, it writes a short standard.

This pointed to a possible gap in `process-pr-comments`. For a repeated review point, the text of that skill asks only for a draft sentence. We tested it with three comments on the same naming point and a repository that uses the linter Ruff. In 3 of 3 runs, the present skill also proposed the lint rule `N802` and the line of the configuration file. So it needs no change.

## Check of the numbers

The app is [public](https://github.com/mattpocock/course-video-manager), with no license on its page. We read it on December 24, 2026.

- [The first pull request](https://github.com/mattpocock/course-video-manager/pull/2734) adds 22,505 lines. Generated database snapshots are 16,458 of them, so about 6,000 lines are left for a reader.
- The author split it into nine pull requests. He left 12 comments on three of them.
- The retro led to 17 issues. Four days later, the app got a lint baseline and a rule against comments. The issues are still open.

## Decision

Line numbers are from commit [`c8005421`](https://github.com/Vasar007/vasar-plugins-marketplace/tree/c8005421). `S/` is `essentials/dev-essentials/skills/`, and `C/` is `essentials/dev-essentials/commands/`.

| Points | Verdict | Place or reason |
| --- | --- | --- |
| A repeated review point becomes a check first | Already there | `S/engineering-discipline/SKILL.md:96`. The run of `process-pr-comments` proposed the check in 3 of 3 runs |
| Settle the terms first, and test a border with a concrete case | Already there | `S/decision-interview/SKILL.md:31`, `references/round-format.md:14` |
| The agent finds the facts, and the user ends the interview | Already there | `S/decision-interview/SKILL.md:28` and `:45` |
| A decision record only for a choice that is hard to undo | Already there | `S/decision-interview/references/record-rules.md:21` |
| Leave the implementer no open decision | Already there | `S/engineering-discipline/SKILL.md:17` |
| A person reads risky files with more care | Already there | `C/help-review-pr.md:87` |
| A reviewer of a large diff names what it did not read, with no word limit | Already there | `S/review-loop/references/reviewer-briefs.md:42` |
| Fix the document that teaches a rejected pattern | Already there | A test of the present skill passed 3 of 3 runs |
| Ask one question at a time for a hard point | No change | The user can ask for it in one sentence |
| Several throwaway prototypes, and no copy of their code | No change | No unit builds prototypes |
| A stack of pull requests, a feature flag, and the migration alone | No change | The plugins open no stacks |
| Groups of five findings for each fixer | No change | No record shows a fixer with too much work here |
| A unit that reads all session logs after a run | No change | The maintainer closed this job as a unit before. No new need is on record |
| A limit of about 150,000 tokens for good work | No change | The author gives no measure |

## Limits

- The session logs are not public, so the numbers about the agents come only from the screen of the author.
- Some checks of the retro landed. We found no measure that shows better later runs.
- The camera picture covers the end of some lines, and we did not read the last item of the retro.
- We ran none of the skills of the author.
