# Research: the post on shipping with Claude Code

The source is the post ["A practical guide to shipping with Claude Code"](https://claude.dev/blog/the-work-after-you-open-a-pr/) by Addy Osmani, published on November 24, 2026. The analysis ran in November 2026 and judged each point of the post against the skills of `dev-essentials`. One point became a trust filter in `process-pr-comments`, and two points stay candidates.

## TL;DR

- [What was useful](#what-was-useful): P5, a trust filter for the authors of pull request comments, became issue #375 and draft pull request #379. P3 and P14 stay candidates.
- [What was not useful](#what-was-not-useful): the skills already cover most points, or the point belongs to a service of Claude Code.
- [What was done](#what-was-done): two review rounds, and the first one found a High finding that is now fixed. No eval ran yet, so the pull request stays a draft.

## Summary of the source

After a pull request opens, small tasks come back: a failed CI check, review comments, and a conflict with the base branch. The post first tells the author to run `/code-review` on the branch before the push. The `/ship` command then commits, pushes, opens the pull request, reviews it, and starts a watch. The `/steward` command starts only the watch. A watch is the work of Claude on the open pull request for up to seven days. Claude fixes failed checks, merges the base branch, and answers comments. The watch reads only the comments "by you, people with write access, and the Claude GitHub App". It never merges, and it escalates large decisions to the author. The post then tells the team to put each repeated item in a file, for example repeated review comments in `CLAUDE.md` or `REVIEW.md`.

## What was useful

### P5: act only on comments of trusted logins

- The point: the watch acts only on comments from trusted authors. These are the author, people with write access, and the Claude app.
- The gap: `process-pr-comments` filters bots by an allow list, but a comment of a person from any GitHub login goes on to the fix step. Example: a user runs `process-pr-comments --mode full loop` on a pull request in a public repository. A stranger posts a `**[ToFix]**` comment with a change. The skill then implements it, commits, and pushes under the name of the author, with no question.
- The decision: change it, with the score high.
- Links: issue [#375](https://github.com/Vasar007/vasar-plugins-marketplace/issues/375) and draft pull request [#379](https://github.com/Vasar007/vasar-plugins-marketplace/pull/379).

### P3: name a next step when the merge-pr gate fails (candidate)

- The point: failed checks and conflicts with the base branch need work after the pull request opens.
- The gap: `merge-pr` stops on a failed gate and names no tool for the fix.
- The decision: not done now. The analysis gave it the score medium, but its real use is low. The user already sees the failed check. It stays a candidate.

### P14: a list of rule candidates in the cycle log (candidate)

- The point: a review comment that repeats becomes a rule. The bar is two pull requests, and a person approves the rule.
- The gap: `process-pr-comments` fixes a repeated point, but no step suggests a rule for it.
- The decision: not done now. The analysis gave it the score medium, but its real use is low. A point that repeats inside one pull request is rare. It stays a candidate.

## What was not useful

| Id | Point | Reason |
| --- | --- | --- |
| P1 | Review the branch before the push. | The finish step already needs a clean review loop before the push. |
| P2 | `/ship` commits all changes with `git add -A`. | The marketplace forbids `git add -A`, which is stricter than `/ship`. |
| P4 | `/ship` reviews and watches, and `/steward` only watches. | The split of review work and comment work already exists. |
| P6 | The watch reads the comments of the Claude GitHub App. | The value depends on a login that the docs do not name, and the repositories of the maintainer do not use the service. |
| P7 | The watch needs its own checkout. | The explicit staging of `process-pr-comments` already keeps the work of the user out of its commits. |
| P8 | A watch runs code from the base branch on your machine. | `process-pr-comments` merges no base branch, so code from the base does not run through it. |
| P9 | The watch never merges and leaves out rule files. | No merge step exists, and a ban on rule files blocks real requests of reviewers. |
| P10 | With auto-merge on, a fix push can merge the pull request. | The case needs auto-merge, the full mode, and approvals that stay after a push, and no known user meets all three. |
| P11 | Watch commits skip the git hooks. | The marketplace keeps the git hooks and never passes `--no-verify`. |
| P12 | The watch escalates a redesign or a security issue. | Bucket A2, the `[ToDiscuss]` tag, and the security stop of `merge-pr` already escalate. |
| P13 | At most three pushes for one issue. | The stalemate rule and the `--rounds` limit already limit the tries. |
| P15 | `REVIEW.md` holds rules for reviews only. | The repositories of the maintainer have no `REVIEW.md`, and `feature-pipeline` already reads it. |
| P16 | Repeated setup becomes a `verify` skill. | Claude Code loads project skills itself. |
| P17 | Repeated care of pull requests becomes a steward skill file. | Only a repository with the steward file meets the case, and its users can run `/steward` directly. |
| P18 | Run a flaky check again once. | A new run of a check belongs to the fix path of `/steward`, not to the gate of `merge-pr`. |
| P19 | The watch uses quota and ends after seven days. | The expiry of `/loop` and the stop on a closed pull request already limit the cost. |
| P20 | Claude Approvals with a policy file and observe mode. | It is a service for an organization, and the gate of `merge-pr` already reads its check run. |
| P21 | A Claude approval counts as a real approval. | The gate of `merge-pr` and the approval rule already cover it. |
| P22 | The person who calls the agent owns the change. | The `**[AI]**` marker and the approval rules already cover it. |
| P23 | Keep reviews quiet, with a file and a line for each claim. | The triage and the finding format of `review-loop` already cover it. |
| P24 | Commit before a background review with `--fix`. | `process-pr-comments` commits each fix at once. |

## What was done

The change of [#379](https://github.com/Vasar007/vasar-plugins-marketplace/pull/379) adds a trust test to `process-pr-comments`. Three kinds of logins are trusted: the author of the pull request, each login with write access, and each login of the new `trusted` parameter. An untrusted comment gets no fix, no reply, no issue, and no resolve, in every mode. The cycle log names its thread for the user. If the skill cannot read the write access, the login is untrusted.

Two review rounds ran:

- Round 1 found one High finding, two Medium findings, and three Low findings. The High finding: an untrusted reply in a trusted thread still reached the fix step.
- Round 2 found that the High finding and the two Medium findings are closed. It found three Low findings and no finding that blocks the merge. A third commit fixed the three Low findings.

What is still open: no eval ran. Every eval case of this skill needs a shell tool, and the machine of the run does not have one. So the pull request stays a draft until the evals run.

## Not confirmed

- The analysis did not find the GitHub login of the findings of the Code Review service, or whether they start with a review header (P6).
- The analysis did not find the limit of three pushes for one issue in the docs of `/ship` and `/steward`. Only the post states it (P13).
- The analysis searched the repositories of the maintainer only to a depth of three folders for `REVIEW.md` and a steward skill file (P15, P17).
- The analysis did not call the GitHub tool that reads the auto-merge state of a pull request (P10).
