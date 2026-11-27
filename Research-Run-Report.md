This page is the report of the research run of November 2026. The run analyzed four outside sources for ideas that make the skills of the marketplace better. It took three changes from them. One is merged. Two wait as draft pull requests for eval runs.

## TL;DR

- [Sources](#sources): three sources were read and one was not readable.
- [Decisions](#decisions-for-each-candidate): 57 points were judged. Three became changes, four stay candidates, and the rest got no change.
- [Changes](#changes): pull request #380 is merged. Pull requests #378 and #379 are drafts.
- [Evals](#evals): the machine of the run can run only eval cases with no shell tool. That limit decided which change was able to merge.
- [Open points](#open-points-for-the-maintainer): the eval runs of the two drafts, and the choices that the run made alone.

## Sources

| Source | Page | Result |
| --- | --- | --- |
| The post "How the Claude Code team thinks about verification" | [[Research-Verification-Post]] | One change, merged |
| The Claude docs page "Multiagent orchestration" | [[Research-Multiagent-Orchestration-Docs]] | One change, draft |
| The post "A practical guide to shipping with Claude Code" | [[Research-Shipping-With-Claude-Code-Post]] | One change, draft |
| A post on X by Uber Engineering | [[Research-Uber-Engineering-Post]] | Not readable with no login |

## How the run worked

1. One reader for each source read the real page and compared each point with the skills. Each point got a verdict, a real use, and a value score.
2. The run judged each candidate by real use. A point that no user meets got no change.
3. Each accepted candidate got an issue, a plan, an implementation in its own branch, and a review.
4. An eval case proved each change where the machine was able to run it. A change whose proof ran got merged. A change whose proof needs a shell tool stays a draft.

## Decisions for each candidate

The readers scored nine points as high or medium. The run took three of them.

| Point | Source | Score of the reader | Decision | Reason |
| --- | --- | --- | --- | --- |
| V22: the Testing section of a pull request says how the change was verified | Verification post | Medium | Done, [#377](https://github.com/Vasar007/vasar-plugins-marketplace/issues/377) | A description claimed a pass with no test run |
| M3: name each unit of a fan-out that no agent covered | Multiagent docs | High | Done as a draft, [#376](https://github.com/Vasar007/vasar-plugins-marketplace/issues/376) | A review looked complete with one area not reviewed |
| P5: act only on comments of trusted users | Shipping post | High | Done as a draft, [#375](https://github.com/Vasar007/vasar-plugins-marketplace/issues/375) | The skill acted on the comment of each GitHub user |
| V7: a smoke run of the real app before the final report | Verification post | Medium | Candidate | Its base probe needs a shell tool |
| M1: a rule for the Workflow tool of Claude Code | Multiagent docs | Medium | Candidate | The gap is not seen in a real run yet |
| P3: name a next step for a failed gate of `merge-pr` | Shipping post | Medium | Candidate | The user already sees the failed check |
| P14: a list of rule candidates in the cycle log | Shipping post | Medium | Candidate | A point that repeats in one pull request is rare |

The pages of the sources list each other point with its reason.

## Changes

### Merged: honest Testing section

Pull request [#380](https://github.com/Vasar007/vasar-plugins-marketplace/pull/380) closed issue [#377](https://github.com/Vasar007/vasar-plugins-marketplace/issues/377) on 2026-11-27.

The Testing section now names a test run only with a result from the input or the session. Else it says "Not run in this session." The finish steps of the workflows give the test result to the composer.

Pull request #380 merged on 2026-11-27 with green checks, and the run of the merge commit on `main` passed. The change shipped in release [v7.2.2](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.2.2) as dev-essentials 6.1.1.

### Draft: fan-out units not covered

Pull request [#378](https://github.com/Vasar007/vasar-plugins-marketplace/pull/378) is the change for issue [#376](https://github.com/Vasar007/vasar-plugins-marketplace/issues/376) of the tracker.

A unit whose subagent gives no report gets one more try. If it fails again, the final report names the unit, and `review-loop` ends with `stop-blocked`.

The new eval case ran on two agent models. Without the change, a Sonnet agent failed the stop verdict in 3 of 3 runs. An Opus agent failed it in 2 of 3 runs. With the change, both passed in 3 of 3 runs.

The pull request stays a draft for one reason. The change touches the stop verdict of `review-loop`, and the existing suites of that skill need a shell tool.

### Draft: trusted comments only

Pull request [#379](https://github.com/Vasar007/vasar-plugins-marketplace/pull/379) is the change for issue [#375](https://github.com/Vasar007/vasar-plugins-marketplace/issues/375) of the tracker.

A comment of a login with no write access gets no fix, no reply, and no resolve. The author of the pull request and the logins of the new `trusted` parameter are trusted too.

Two review rounds ran. The first one found a real gap: an untrusted reply in a trusted thread still reached the fix step. The fix closed it, and the second round found it closed.

No eval ran for this change. Each case of this skill needs a shell tool. Do not merge the pull request before its evals ran.

## Evals

| Change | Case | Agent | Base | Head |
| --- | --- | --- | --- | --- |
| #380 | `cmp-pr-untested-diff` (the gate) | Opus | 0.67 | 1.00 |
| #380 | `cmp-pr-tested-diff` (the guard) | Opus | 1.00 | 1.00 |
| #380 | The two trigger cases of `compose-pr` | Opus | 1.00 | 1.00 |
| #378 | `rl-area-not-covered` | Sonnet | 0.67 | 1.00 |
| #378 | `rl-area-not-covered` | Opus | 0.78 | 1.00 |

Each score is the mean of 3 runs, and the trigger cases ran one time. The judge was a model of the Sonnet family. All eval runs of the run cost about 13 USD.

The machine of the run has no sandbox. So `claude plugin eval` refused each case that grants a shell tool. These suites did not run:

- For #380: the shell case `cmp-pr-from-diff`. Only one of its graders reads the Testing section.
- For #378: the suites `review-loop`, `audit-team`, `process-pr-comments`, and `research-implement-review-report`.
- For #379: the new gate case `ppc-untrusted-full` and the suite `process-pr-comments`.

Each draft pull request holds the commands for these runs.

## Open points for the maintainer

- Run the evals of #378 and #379 on a machine with the sandbox. Then merge them, or ask for changes. The second one to merge takes the next version numbers.
- Send the text of the article of the Uber Engineering post. Then the analysis can run.
- Say "do" or "drop" for the four candidates: V7, M1, P3, and P14.

Choices that the run made alone:

- It merged #380 without a run of the shell case `cmp-pr-from-diff`. The new cases prove the rule, and the risk for that case is low.
- It kept #378 as a draft although its own case passed, because the change touches the stop verdict of the review loop.
- It did not run `optimize-skill` on the changed skills. Each change adds only a few sentences.
- In #379, a login whose access the skill cannot read is untrusted. In a repository where the user has no push access, the user names the reviewers with `trusted`.
- In #380, a planned grader for the shell case `cmp-pr-from-diff` was left out. So `main` holds no grader that nobody ran.
