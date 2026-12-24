# The catch-up skill of tstack

[Video by Theo](https://www.youtube.com/watch?v=oOSVfJ3PUIs), December 17, 2026, also [posted on X](https://x.com/theo/status/2134164303947460643). The skills are in [t3dotgg/tstack](https://github.com/t3dotgg/tstack), MIT license, read at commit `b4260d8` on December 23, 2026.

A person with many open agent threads comes back to one of them. Before the agent resumes the work, `catch-up` makes it ask what is still needed. Is the pull request merged? Does the problem still exist on the default branch? Is another person further along? Then the agent drops or continues the work, and writes a summary that a person reads in 15 seconds.

## What was useful

We tried the read-only part by hand on two old branches. Both ended as "drop", and both showed a trap:

- After a squash merge, `git merge-base --is-ancestor` and `git cherry` report the branch as not merged. The pull request shows the truth: it is merged, and its head commit is the tip of the branch.
- One branch had no pull request and a diff of 169 files. Its fix was already on the default branch, through a pull request from another branch. The closed issue led to it.

## Decision

Line numbers are from commit [`6eaa32b5`](https://github.com/Vasar007/vasar-plugins-marketplace/tree/6eaa32b5). `S/` is `essentials/dev-essentials/skills/`.

| Point | Verdict | Place or reason |
| --- | --- | --- |
| Find out what is still needed before a resume | No change | No skill does this. It starts as a personal workflow note, see [[Research-Skill-Or-Workflow-Note]]. It can become a skill after real use |
| Close pull requests and force-push with no question | No change | Conflict with the hard stops in `S/work-modes/SKILL.md:40` |
| Let three models review until each gives 10 of 10 (`council`) | No change | `S/review-loop/SKILL.md:90` has two reviewers, and `:23` limits the cycles (corrected on 2026-12-24, see below) |
| Stop a review that makes the change grow | Already there | `S/review-loop/SKILL.md:20` and `:108` |
| Treat a handoff as context, not as proof (`takeover`) | Already there | `S/engineering-discipline/SKILL.md:55` |
| Finish a pull request, but never merge it (`full-stop`) | Already there | `S/work-modes/references/finish.md:10` |

## Limits

Theo says that more than half of the old threads go away after `catch-up`, with no count. We read the captions and samples of the frames, and six of the skills. Neither of our two branches ended as "continue", so that path is untested.

## Corrections of December 24, 2026

- `council`: the page says that the reviews run until each model gives 10 of 10. The [skill](https://github.com/t3dotgg/tstack/blob/b4260d8/skills/council/SKILL.md) runs new rounds until each model gives the asked score or is satisfied. The verdict stays "No change".
