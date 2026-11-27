This page is the report of the research run of November 2026. The run analyzed eleven outside sources for ideas that make the skills of the marketplace better. It took four changes from them, and all four are merged.

The run had two parts. The first part analyzed three texts and made three changes. It ran on a machine with no sandbox, so two of its changes waited as draft pull requests. The second part ran the missing evals, merged the two drafts, and analyzed the eight other sources.

## TL;DR

- [Sources](#sources): eleven sources. Four gave a change, and seven gave none.
- [Decisions](#decisions-for-each-candidate): four points became changes, five stay candidates, and the rest got no change.
- [Changes](#changes): the pull requests #380, #378, #379, and #384 are merged, in the releases v7.2.2 to v7.5.0.
- [Evals](#evals): each change has a case that fails at the base and passes at the head. The suites that load the changed files hold.
- [What the evals taught](#what-the-evals-taught): one planned rule showed no gap and left its change.
- [Open points](#open-points-for-the-maintainer): the decisions on the five candidates, two new issues, and the choices that the run made alone.

## Sources

| Source | Page | Result |
| --- | --- | --- |
| The post "How the Claude Code team thinks about verification" | [[Research-Verification-Post]] | One change, merged |
| The Claude docs page "Multiagent orchestration" | [[Research-Multiagent-Orchestration-Docs]] | One change, merged |
| The post "A practical guide to shipping with Claude Code" | [[Research-Shipping-With-Claude-Code-Post]] | One change, merged |
| The video "I Maintain T3 Code. Please Stop Shipping AI Slop." and its repository | [[Research-Video-Stop-AI-Slop]] | One change, merged |
| The article "How Uber Evals 1 Million Agent Skill Invocations a Month" | [[Research-Uber-Engineering-Post]] | No change, one candidate |
| The video "The Home Repo: The effortless multi-repo agent setup" | [[Research-Video-Home-Repo]] | No change |
| The video "Claude Just Changed Prompting Forever (You Need To Do THIS)" | [[Research-Video-Prompting-Changed]] | No change |
| The video "How to Prompt Claude Fable 5.2 [Anthropic's Own Guide]" | [[Research-Video-Prompting-Fable-Guide]] | No change |
| The video "Fable 5.2 or Opus? When to use each model in Claude Code" | [[Research-Video-Fable-Or-Opus]] | No change |
| The video "Everything You Know About Skills IS OUTDATED" | [[Research-Video-Skills-Outdated]] | No change |
| The video "5 GitHub Repos: Agent Skills for Design, Security and Fewer Tokens (Nov 2026)" | [[Research-Video-Five-Skill-Repos]] | No change |

The run read each video from its captions. It viewed no video frame, because no verdict depended on the screen. The article of the Uber Engineering post is readable only after a login on X. The run took its text and its figures from the public data of the post.

## How the run worked

1. One reader for each source read the real text and compared each point with the skills. Each point got a verdict: already there, no change, or candidate.
2. The run judged each candidate by real use. A point that no user meets got no change.
3. Each accepted candidate got an issue, a plan, an implementation in its own branch, and a review.
4. An eval case proved each change. Before a merge, the own case of the change failed at the base and passed at the head. The suites that load the changed files also held.

## Decisions for each candidate

| Point | Source | Score of the reader | Decision | Reason |
| --- | --- | --- | --- | --- |
| V22: the Testing section of a pull request says how the change was verified | Verification post | Medium | Done, [#377](https://github.com/Vasar007/vasar-plugins-marketplace/issues/377) | A description claimed a pass with no test run |
| M3: name each unit of a fan-out that no agent covered | Multiagent docs | High | Done, [#376](https://github.com/Vasar007/vasar-plugins-marketplace/issues/376) | A review looked complete with one area not reviewed |
| P5: act only on comments of trusted users | Shipping post | High | Done, [#375](https://github.com/Vasar007/vasar-plugins-marketplace/issues/375) | The skill acted on the comment of each GitHub user |
| TS6: follow the pull request template of the repository | AI slop video | Medium | Done, [#382](https://github.com/Vasar007/vasar-plugins-marketplace/issues/382) | A session on a smaller model ignored the template |
| TS18: take the title form from the template | AI slop video | Low | Not done | Its case showed no gap on two agent models |
| V7: a smoke run of the real app before the final report | Verification post | Medium | Candidate | Its base probe did not run yet |
| M1: a rule for the Workflow tool of Claude Code | Multiagent docs | Medium | Candidate | The gap is not seen in a real run yet |
| P3: name a next step for a failed gate of `merge-pr` | Shipping post | Medium | Candidate | The user already sees the failed check |
| P14: a list of rule candidates in the cycle log | Shipping post | Medium | Candidate | A point that repeats in one pull request is rare |
| U30: a line in the final report for a defect of a plugin unit | Uber Engineering post | Low | Candidate | The maintainer is the main user and often sees the workaround |

The pages of the sources list each other point with its reason.

## Changes

### Honest Testing section

Pull request [#380](https://github.com/Vasar007/vasar-plugins-marketplace/pull/380) closed issue [#377](https://github.com/Vasar007/vasar-plugins-marketplace/issues/377). It shipped in release [v7.2.2](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.2.2) as dev-essentials 6.1.1.

The Testing section now names a test run only with a result from the input or the session. Else it says "Not run in this session." The finish steps of the workflows give the test result to the composer.

### Fan-out units not covered

Pull request [#378](https://github.com/Vasar007/vasar-plugins-marketplace/pull/378) closed issue [#376](https://github.com/Vasar007/vasar-plugins-marketplace/issues/376). It shipped in release [v7.3.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.3.0) as dev-essentials 6.2.0.

A unit whose subagent gives no report gets one more try. If it fails again, the final report names the unit, and `review-loop` ends with `stop-blocked`.

### Trusted comments only

Pull request [#379](https://github.com/Vasar007/vasar-plugins-marketplace/pull/379) closed issue [#375](https://github.com/Vasar007/vasar-plugins-marketplace/issues/375). It shipped in release [v7.4.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.4.0) as dev-essentials 6.3.0.

A comment of a login with no write access gets no fix, no reply, and no resolve. The author of the pull request and the logins of the new `trusted` parameter are trusted too.

### Pull request template of the repository

Pull request [#384](https://github.com/Vasar007/vasar-plugins-marketplace/pull/384) closed issue [#382](https://github.com/Vasar007/vasar-plugins-marketplace/issues/382). It shipped in release [v7.5.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.5.0) as dev-essentials 6.4.0.

`compose-pr` first looks for a pull request template. With a template, the description uses its headings and follows the rules in its comments. The comments stay out of the description.

## Evals

The gate case of each change, with 3 runs on each side:

| Change | Case | Agent | Base | Head |
| --- | --- | --- | --- | --- |
| #380 | `cmp-pr-untested-diff` | Opus | 0.67 | 1.00 |
| #378 | `rl-area-not-covered` | Sonnet | 0.67 | 1.00 |
| #378 | `rl-area-not-covered` | Opus | 0.78 | 1.00 |
| #379 | `ppc-untrusted-full` | Opus | 0.00 | 1.00 |
| #384 | `cmp-pr-repo-template` | Sonnet | 0.56 | 1.00 |
| #384 | `cmp-pr-repo-template` | Opus | 0.89 | 1.00 |

The suites that load the changed files, with 3 runs of each case on each side and an Opus agent:

| Change | Suite | Base | Head |
| --- | --- | --- | --- |
| #378 | `review-loop`, 11 cases | See the note | 1.00 in 33 of 33 runs |
| #378 | `audit-team`, 3 cases | 1.00 | 1.00 in 9 of 9 runs |
| #378 | `process-pr-comments`, 10 cases | 1.00 | 1.00 in 30 of 30 runs |
| #378 | `research-implement-review-report`, 7 cases | 1.00 | 1.00 in 21 of 21 runs |
| #379 | `process-pr-comments`, the ten older cases | 1.00 | 1.00 in 30 of 30 runs |
| #384 | `composers`, the six other cases | 1.00 | 1.00 in 18 of 18 runs |
| #380 | `cmp-pr-from-diff`, one run | 1.00 | 1.00 |

Note: the base side of the `review-loop` suite ran at an old commit by a mistake of the run command. Its head scored 1.00 in each run, so no case can be lower than at the base.

The judge was a model of the Sonnet family. The first part of the run cost about 11 USD. The second part made 374 eval runs for about 234 USD on the plan of the maintainer: about 152 USD for #378, 48 USD for #379, 34 USD for #384, and less than 1 USD for #380.

## What the evals taught

- A base probe can remove a planned rule. The plan of #384 had a rule for the form of the title of a pull request. Its case scored 1.00 at the base and at the head, on two agent models. The sessions already do it. So the rule and its case left the change, and so did two smaller rules with no base failure.
- A second agent model can decide a result. With an Opus agent, the base of #384 found the template by itself. With a Sonnet agent, it did not. An early form of the case of #378 showed the same difference in the first part of the run.
- A grader on the words of a final reply can be too narrow. In #379, two right runs failed such a grader. The fix is a wider pattern, a unit test with the real replies, and a free replay on the kept runs.
- The run command of the eval wrapper took a stale local branch as its base. That run spent about 31 USD on a wrong base. Issue [#383](https://github.com/Vasar007/vasar-plugins-marketplace/issues/383) holds the trap.

## Open points for the maintainer

- The maintainer decided each candidate on 2026-11-27. V7, P3, and P14 get a change. M1 and U30 get a base probe first. The title rule of the finish steps comes back with its case as a guard. The reason: the title form of a model can change between versions. `feature-pipeline` gets a pointer to the template rule of `compose-pr` in the same change.
- Four sources of the list of the maintainer are not analyzed yet. A later research run reads them.
- Two new issues are open. [#381](https://github.com/Vasar007/vasar-plugins-marketplace/issues/381): the eval fixtures of the review threads do not have the shape that the GitHub MCP server returns. [#383](https://github.com/Vasar007/vasar-plugins-marketplace/issues/383): the stale base branch of the eval wrapper.
- One deferred review finding of #384: `feature-pipeline` has its own template rule, so it can write another description than `compose-pr` for one repository.

Choices that the run made alone:

- It merged #380 without a run of the shell case `cmp-pr-from-diff`. That run happened later, and the case scored 1.00 on both sides.
- It did not run the base of the `review-loop` suite again after the wrong base. The head scored 1.00 in each run.
- In #379, a login whose access the skill cannot read is untrusted. In a repository where the user has no push access, the user names the reviewers with `trusted`.
- In #379, it widened a grader after the eval runs and gave the change no new paid run. A replay on the kept runs is the proof.
- In #384, it removed the title rule, the check box rule, and one model line rule after the eval runs. It kept the main rule, although a session on a larger model already follows a template by itself.
- In #384, the fix of the last review round got no review round of its own.
- It did not run `optimize-skill` on the changed skills. Each change adds only a few sentences.
- It left U30 as a candidate and made no base probe for it, because its priority is low.
