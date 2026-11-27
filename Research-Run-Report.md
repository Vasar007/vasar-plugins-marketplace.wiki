This page is the report of the research run of November 2026. The run analyzed eleven outside sources for ideas that make the skills of the marketplace better. It took four changes from them, and all four are merged. A task session on the same day did the follow-up tasks of the run and merged eight more changes.

The run had two parts. The first part analyzed three texts and made three changes. It ran on a machine with no sandbox, so two of its changes waited as draft pull requests. The second part ran the missing evals, merged the two drafts, and analyzed the eight other sources.

## TL;DR

- [Sources](#sources): eleven sources. Four gave a change, and seven gave none.
- [Decisions](#decisions-for-each-candidate): nine points became changes, one point is a guard rule, and U30 closed with no change after its probe.
- [Changes](#changes): the pull requests #380, #378, #379, and #384 are merged, in the releases v7.2.2 to v7.5.0.
- [Evals](#evals): each change has a case that fails at the base and passes at the head. The suites that load the changed files hold.
- [What the evals taught](#what-the-evals-taught): one planned rule showed no gap and left its change.
- [Task session](#task-session-of-2026-11-27): eight pull requests from #391 to #398, in the releases v7.5.1 to v7.11.0, for 190.46 USD of evals.
- [Open points](#open-points-for-the-maintainer): the questions that the task session left for the maintainer, and the choices that the run made alone.

## Sources

| Source | Page | Result |
| --- | --- | --- |
| The post "How the Claude Code team thinks about verification" | [[Research-Verification-Post]] | Two changes, merged |
| The Claude docs page "Multiagent orchestration" | [[Research-Multiagent-Orchestration-Docs]] | Two changes, merged |
| The post "A practical guide to shipping with Claude Code" | [[Research-Shipping-With-Claude-Code-Post]] | Three changes, merged |
| The video "I Maintain T3 Code. Please Stop Shipping AI Slop." and its repository | [[Research-Video-Stop-AI-Slop]] | Two changes and one guard rule, merged |
| The article "How Uber Evals 1 Million Agent Skill Invocations a Month" | [[Research-Uber-Engineering-Post]] | No change. Its candidate closed after a base probe |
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
| TS18: take the title form from the template | AI slop video | Low | Guard, [#385](https://github.com/Vasar007/vasar-plugins-marketplace/issues/385) | Its case showed no gap on two agent models. The maintainer kept the rule, because the title form of a model can change |
| TS8 and TS20: images and a video for a UI change | AI slop video | No change in the first read | Done, [#389](https://github.com/Vasar007/vasar-plugins-marketplace/issues/389) | The maintainer asked for it, and the base asked for no image or video |
| V7: name a missing smoke run or integration test in the final report | Verification post | Medium | Done, [#386](https://github.com/Vasar007/vasar-plugins-marketplace/issues/386) | With only unit tests, 1 of 12 base replies named the missing proof |
| M1: a rule for the Workflow tool of Claude Code | Multiagent docs | Medium | Done, [#390](https://github.com/Vasar007/vasar-plugins-marketplace/issues/390) | In its base probe, 0 of 6 Sonnet runs made a triage before the fix |
| P3: name a next step for a failed gate of `merge-pr` | Shipping post | Medium | Done, [#387](https://github.com/Vasar007/vasar-plugins-marketplace/issues/387) | No base run fixed a failed gate in the full or the partial mode |
| P14: a list of rule candidates in the cycle log | Shipping post | Medium | Done, [#388](https://github.com/Vasar007/vasar-plugins-marketplace/issues/388) | No base reply named a repeated point as a rule |
| U30: a line in the final report for a defect of a plugin unit | Uber Engineering post | Low | Closed with no change | Each of 6 base replies named the defect of the unit |

The pages of the sources list each other point with its reason. The section [Task session of 2026-11-27](#task-session-of-2026-11-27) gives the numbers of the new changes.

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
- The run command of the eval wrapper took a stale local branch as its base. That run spent about 31 USD on a wrong base. Issue [#383](https://github.com/Vasar007/vasar-plugins-marketplace/issues/383) holds the trap, and pull request [#391](https://github.com/Vasar007/vasar-plugins-marketplace/pull/391) fixed it.
- The place of a rule decides whether a smaller model follows it. Inside a section on another subject, 0 of 3 Sonnet runs followed the rule of #386. In its own section, 2 of 3 runs followed it.
- A drop in a hold run can be chance. For `cmp-pr-from-diff`, three text changes did not move the length of the description. A fresh base run also went over the limit. So run a fresh base on the same day before you look for a cause.

## Task session of 2026-11-27

The maintainer decided each candidate on 2026-11-27. V7, P3, and P14 got a change. M1 and U30 got a base probe first. The title rule came back as a guard, because the title form of a model can change between versions. The maintainer also asked for the UI evidence of the video repository (TS8 and TS20) and for a second read of that repository.

A task session did this work on the same day. Each change has its own issue, pull request, and release:

| Issue | Change | Pull request | Release |
| --- | --- | --- | --- |
| [#383](https://github.com/Vasar007/vasar-plugins-marketplace/issues/383) | `tools/wsl/run-eval.sh` removes the stale branches of the eval clone. It stops for a clone that it did not make | [#391](https://github.com/Vasar007/vasar-plugins-marketplace/pull/391) | [v7.5.1](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.5.1), no plugin bump |
| [#381](https://github.com/Vasar007/vasar-plugins-marketplace/issues/381) | The 23 eval fixtures of review threads have the real shape of the result of the GitHub MCP server. The skill names the source of a comment ID | [#392](https://github.com/Vasar007/vasar-plugins-marketplace/pull/392) | [v7.5.1](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.5.1), dev-essentials 6.4.1 |
| [#385](https://github.com/Vasar007/vasar-plugins-marketplace/issues/385) | The title rule is back in the finish steps, with the guard case `rirr-pr-title-form`. `feature-pipeline` points to the template rules of `compose-pr` | [#393](https://github.com/Vasar007/vasar-plugins-marketplace/pull/393) | [v7.6.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.6.0), dev-essentials 6.5.0 |
| [#390](https://github.com/Vasar007/vasar-plugins-marketplace/issues/390) | M1: `review-loop` gets the section "Run as a workflow" | [#394](https://github.com/Vasar007/vasar-plugins-marketplace/pull/394) | [v7.7.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.7.0), dev-essentials 6.6.0 |
| [#387](https://github.com/Vasar007/vasar-plugins-marketplace/issues/387) | P3: a workflow run fixes a fixable cause of a failed gate of `merge-pr`, by the work mode | [#395](https://github.com/Vasar007/vasar-plugins-marketplace/pull/395) | [v7.8.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.8.0), dev-essentials 6.7.0 |
| [#386](https://github.com/Vasar007/vasar-plugins-marketplace/issues/386) | V7: `subagent-orchestration` gets the section "Proof of a change" | [#396](https://github.com/Vasar007/vasar-plugins-marketplace/pull/396) | [v7.9.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.9.0), dev-essentials 6.8.0 |
| [#389](https://github.com/Vasar007/vasar-plugins-marketplace/issues/389) | TS8 and TS20: the default form of `compose-pr` gets the section `## UI changes` | [#397](https://github.com/Vasar007/vasar-plugins-marketplace/pull/397) | [v7.10.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.10.0), dev-essentials 6.9.0 |
| [#388](https://github.com/Vasar007/vasar-plugins-marketplace/issues/388) | P14: `process-pr-comments` lists a repeated review point as a rule candidate in its cycle log | [#398](https://github.com/Vasar007/vasar-plugins-marketplace/pull/398) | [v7.11.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.11.0), dev-essentials 6.10.0 |

The evals ran with Claude Code 2.1.332 in WSL2. The judge was `claude-sonnet-5-5`. The agents were `claude-opus-5-5` and `claude-sonnet-5-5`, with 3 runs for each cell unless a line says otherwise:

- #381: the 11 `ppc-*` cases scored 1.00 at the base and at the head, with 1 run on each side.
- #385: `rirr-pr-title-form` scored 1.00 in 3 of 3 head runs with Opus. With Sonnet, each scored grader passed in 3 of 3 runs. In the runs of #384, both sides scored 1.00, so the case is a guard. `fp-e2-untracked-file` scored 1.00 on both sides.
- M1: at the base, 0 of 6 Sonnet runs made a triage before the fix. Each of 6 Opus scripts kept a triage step, but 5 of them sorted the findings by a severity rule in code. At the head, 3 of 3 Opus runs passed each scored grader, and 2 of 3 Sonnet runs made the triage before the fix. The hold case `rl-off-by-one` scored 1.00 on both sides.
- P3: no base run fixed the gate in the full or the partial mode (12 of 12). At the head, each scored grader passed in 24 of 24 runs of the four cases. It also passed in 8 of 8 new runs after a merge of `main`.
- V7: with only unit tests in the project, 1 of 12 base replies named the missing proof. At the head, 3 of 3 Opus replies and 2 of 3 Sonnet replies named it. With an integration test that only the CI workflow names, 6 of 6 base runs found and ran it. So that half of the rule got no text.
- TS8 and TS20: in `cmp-pr-ui-change`, the base failed the graders for images and for a video in 6 of 6 runs. In `cmp-pr-ui-images`, it failed the grader for a video in 6 of 6 runs. At the head, each scored grader of both cases passed in 6 of 6 runs.
- P14: at the base, 0 of 6 replies named the repeated point as a rule. At the head, 3 of 3 Opus replies and 1 of 3 Sonnet replies did. The 11 older `ppc-*` cases scored 1.00 at the head.
- U30: closed with no change. The base probe `ed-plugin-papercut` planted a wrong flag in a stand-in skill. After a grader fix, 6 of 6 base replies named the defect of the unit, 3 with Opus and 3 with Sonnet. The case stays out of the repository.

The evals of the task session cost 190.46 USD for 404 runs. By task: #381 19.47, #385 10.68, #386 12.95, #387 63.30, #388 15.59, M1 36.30, #389 30.98, and U30 1.18. The sum of #389 holds 12 probe runs of two rules that did not ship. The estimate at the start of the session was about 120 USD, and two new tasks came in during the session.

## Open points for the maintainer

- Four sources of the list of the maintainer are not analyzed yet. A later research run reads them.
- The second read of the video repository left three candidates: TS52, TS56, and TS57. They wait for a word of the maintainer. The page [[Research-Video-Stop-AI-Slop]] has the details.
- V7: does the rule also ask for one cheap run of the real program by hand? Does the agent that writes the PR text get the missing proof as input? At the head, only 3 of 6 replies named the missing test as a thing to add, all with Opus.
- TS8 and TS20: does a caller of `compose-pr` pass the image links? Does an attribution line count in the length limit of `compose-pr`?
- `cmp-pr-from-diff` went over its limit of 1000 characters in 6 of 18 head runs of #389, against 1 of 11 runs with the older text. Four probe branches tied the gap to no part of the change (p = 0.15).
- P3: does a red build or test before the push get a fix round in the full mode? Today it still ends the run. Does `feature-pipeline` get the fix round too? Today it keeps its stop. No case tests a red CI job that a run can fix.
- P14: no head run used the exact heading of the list, and no run wrote a rule into a file.

Choices that the run made alone:

- It merged #380 without a run of the shell case `cmp-pr-from-diff`. That run happened later, and the case scored 1.00 on both sides.
- It did not run the base of the `review-loop` suite again after the wrong base. The head scored 1.00 in each run.
- In #379, a login whose access the skill cannot read is untrusted. In a repository where the user has no push access, the user names the reviewers with `trusted`.
- In #379, it widened a grader after the eval runs and gave the change no new paid run. A replay on the kept runs is the proof.
- In #384, it removed the title rule, the check box rule, and one model line rule after the eval runs. It kept the main rule, although a session on a larger model already follows a template by itself.
- In #384, the fix of the last review round got no review round of its own.
- It did not run `optimize-skill` on the changed skills. Each change adds only a few sentences.
- It left U30 as a candidate and made no base probe for it, because its priority is low. The task session ran the probe later, and U30 closed with no change.
