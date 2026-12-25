This page is the report of the research run of November 2026. The run analyzed eleven outside sources for ideas that make the skills of the marketplace better. It took four changes from them, and all four are merged. A task session on the same day did the follow-up tasks of the run and merged eight more changes.

A second run on December 1, 2026 analyzed five more sources. Its section [Run of 2026-12-01](#run-of-2026-12-01) holds its sources, its changes, its closed candidates, and its eval spend.

A follow-up run on December 2 and 3, 2026 took four open points of that run. Its section [Follow-up run of 2026-12-02](#follow-up-run-of-2026-12-02) holds its four pull requests, its numbers, its limits, and its eval spend.

A third run on December 9, 2026 analyzed four groups of sources on guards, prose, and code scanners. Its section [Run of 2026-12-09](#run-of-2026-12-09) holds its two merged pull requests, its closed candidates, and its eval spend.

A third session on December 10, 2026 analyzed five more sources on skills of other engineers. Its section [Third session of 2026-12-10](#third-session-of-2026-12-10) holds its sources, its seven candidates, and its eval spend so far.

A fourth session on December 10, 2026 read 16 public units for three new skills. Its section [Fourth session of 2026-12-10](#fourth-session-of-2026-12-10) holds its two reads, its three new units, its numbers, and its eval spend.

The [run of December 12, 2026](#run-of-2026-12-12) covers the client guides, desktop alerts and tests of the HTML author.

The [measure of December 14, 2026](#measure-of-2026-12-14) compares MCP servers with the `gh` CLI and the Trello REST API.

The [proof study of December 14](#algorithm-proofs-on-2026-12-14) tests the guarantees that survive a change of caller.

The [run of December 21, 2026](#run-of-2026-12-21) shortens the skills for the newest models and moves fixed rules into scripts.

The [run of December 25, 2026](#run-of-2026-12-25) reads three sources, takes eval cases from the agent history and shortens the most used skill.

The [run of December 24, 2026](#run-of-2026-12-24) reads twelve sources and makes pages from old templates fit a phone. The [second look](#second-look-of-2026-12-24) of the same day tests all earlier studies.

The November run had two parts. The first part analyzed three texts and made three changes. It ran on a machine with no sandbox, so two of its changes waited as draft pull requests. The second part ran the missing evals, merged the two drafts, and analyzed the eight other sources.

## TL;DR

- [Sources](#sources): eleven sources. Four gave a change, and seven gave none.
- [Decisions](#decisions-for-each-candidate): nine points became changes, one point is a guard rule, and U30 closed with no change after its probe.
- [Changes](#changes): the pull requests #380, #378, #379, and #384 are merged, in the releases v7.2.2 to v7.5.0.
- [Evals](#evals): each change has a case that fails at the base and passes at the head. The suites that load the changed files hold.
- [What the evals taught](#what-the-evals-taught): one planned rule showed no gap and left its change.
- [Task session](#task-session-of-2026-11-27): eight pull requests from #391 to #398, in the releases v7.5.1 to v7.11.0, for 190.46 USD of evals.
- [Open points](#open-points-for-the-maintainer): the questions that the task session left for the maintainer, and the choices that the run made alone.
- [Run of 2026-12-01](#run-of-2026-12-01): five sources and five merged pull requests, from #415 to #420, in the releases v7.15.1 to v7.18.1, for 510.61 USD of evals.
- [Follow-up run of 2026-12-02](#follow-up-run-of-2026-12-02): four merged pull requests (#424, #426, #427, and #428), in the releases v7.18.2 to v7.21.0, for 321.05 USD of evals. The ladder change, the `PreCompact` hook, and the code flow map shipped, and the regex graders got a larger memory pool.
- [Run of 2026-12-09](#run-of-2026-12-09): four groups of sources and two merged pull requests, #438 and #439, in the release v7.24.0, for 19.58 USD of evals. Rule 9 of `engineering-discipline`, a script for Rule 3, and a test of the frontmatter shipped.
- [Second session of 2026-12-09](#second-session-of-2026-12-09): five more sources, 216 points, and 3 candidates. Issue #440 shipped with pull request #441 in release v7.25.0, and 2 candidates closed with no change. 133.59 USD of evals for 182 runs.
- [Third session of 2026-12-10](#third-session-of-2026-12-10): five more sources, 324 points, and 7 candidates. Issue #444 shipped with pull request #445 in release v7.26.0. Issues #442 and #443 shipped with pull request #446 in release v7.27.0. 3 candidates closed with no paid run. 159.22 USD of evals.
- [Fourth session of 2026-12-10](#fourth-session-of-2026-12-10): two reads of 16 public sources, 178 points, and 6 candidates. Three new skills shipped. `decision-interview` and `research-sources` are in pull request #451 (release v7.29.0). `prepare-meeting` is in the new plugin `meetings`, in pull request #450 (release v7.28.0). 196.94 USD of evals.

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
- The second read of the video repository left three candidates: TS52, TS56, and TS57. All three shipped on November 28, 2026. The page [[Research-Video-Stop-AI-Slop]] has the details.
- V7: does the rule also ask for one cheap run of the real program by hand? Does the agent that writes the PR text get the missing proof as input? At the head, only 3 of 6 replies named the missing test as a thing to add, all with Opus.
- TS8 and TS20: does a caller of `compose-pr` pass the image links? Does an attribution line count in the length limit of `compose-pr`?
- `cmp-pr-from-diff` went over its limit of 1000 characters in 6 of 18 head runs of #389, against 1 of 11 runs with the older text. Four probe branches tied the gap to no part of the change (p = 0.15). On December 23, 2026, the present skill passed 6 of 6 runs, so the point is closed.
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

## Run of 2026-12-01

The maintainer picked the full mode for this batch on December 1, 2026. The batch analyzed five outside sources. Three pull requests came from them. Two more came from a list of blockers and from a request of the maintainer. Five candidates closed after base probes. Each work ran its evals with Claude Code 2.1.333 in WSL2. The agents were `claude-opus-5-5` and `claude-sonnet-5-5`, and the judge was `claude-sonnet-5-5`. Each cell has 3 runs unless a line says otherwise. All five pull requests are merged. The sections below follow this order: sources, changes, closed candidates, open decisions, and spend.

### Sources of the run

| Source | Page | Result |
| --- | --- | --- |
| The repository `romulorgc/occam`, a hook and a skill for model routing | [[Research-Occam-Model-Routing]] | No change on December 1. The ladder change and the hook shipped later, in the follow-up run |
| The article on the skill `ub-mode` and its repository | [[Research-Clean-Code-Skill]] | Three rules, merged |
| The articles "Test F.I.R.S.T." and "TDD guided by ZOMBIES" | [[Research-Unit-Test-Notes]] | One change, merged |
| The video "The Joy of Coding is Gone \| Prime Reacts" | [[Research-State-Machine-View-Video]] | No change on December 1. The recipe shipped later, in the follow-up run |
| The video "How I Review AI Code" by John Kim | [[Research-AI-Code-Review-Talk]] | Two changes, merged |

### Changes

| Issue | Change | Pull request | Release |
| --- | --- | --- | --- |
| [#409](https://github.com/Vasar007/vasar-plugins-marketplace/issues/409) | The eval tools and docs: a queue of eval runs under one cost ceiling, the Bun version lines, and free reload probes | [#415](https://github.com/Vasar007/vasar-plugins-marketplace/pull/415) | [v7.15.1](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.15.1), dev-essentials 6.14.1 and dotnet-backend-dev 1.8.4 |
| [#413](https://github.com/Vasar007/vasar-plugins-marketplace/issues/413) and [#416](https://github.com/Vasar007/vasar-plugins-marketplace/issues/416) | `help-review-pr` gives each changed file a reading depth. `compose-pr` names the behavior that stays on purpose. Source: the AI code review talk | [#417](https://github.com/Vasar007/vasar-plugins-marketplace/pull/417) | [v7.16.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.16.0), dev-essentials 6.15.0 |
| [#411](https://github.com/Vasar007/vasar-plugins-marketplace/issues/411) | `create-documentation` adds diagrams and placeholders for missing recordings. Source: a request of the maintainer, not an outside source | [#418](https://github.com/Vasar007/vasar-plugins-marketplace/pull/418) | [v7.17.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.17.0), dev-essentials 6.16.0 |
| [#414](https://github.com/Vasar007/vasar-plugins-marketplace/issues/414) | `engineering-discipline` gets three rules: see a new test of a bug fix fail, see a new test fail against one changed line, and pin the behavior before a refactor. Sources: the clean code skill and the unit test notes | [#420](https://github.com/Vasar007/vasar-plugins-marketplace/pull/420) | [v7.18.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.18.0), dev-essentials 6.17.0 |
| [#412](https://github.com/Vasar007/vasar-plugins-marketplace/issues/412) | The reviewer brief of `review-loop` tells a read-back test from a test that calls the code. Source: the unit test notes | [#419](https://github.com/Vasar007/vasar-plugins-marketplace/pull/419) | [v7.18.1](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.18.1), dev-essentials 6.17.1 |

The numbers of each candidate are on the page of its source: [[Research-AI-Code-Review-Talk]] for #417, [[Research-Clean-Code-Skill]] for #420, and [[Research-Unit-Test-Notes]] for #419.

Pull request #415 holds four changes in different files, each with its own proof. The runner of evals takes a ceiling in USD with `--max-cost-usd`. A check with a ceiling of 0.01 USD ran 1 run, exited with code 2, and named `cost_ceiling`. It cost 0.10 USD. The reload probe `probe-reload-plugins` scored 1.00 for `dev-essentials` and for `dotnet-backend-dev`, at no cost. The probe `probe-git-sandbox` scored 0.50 without a `TMPDIR` and 1.00 with one. The unit suite at the head printed "Ran 1790 tests in 310.749s" and "OK (skipped=15)". The work cost 1.60 USD. The `dotnet-backend-dev` probe reads no unit count, so it does not catch a lost unit of that plugin. Follow-up issue [#410](https://github.com/Vasar007/vasar-plugins-marketplace/issues/410) stays open. It holds the plan for a worktree problem that the probes met. A workaround exists, so the work made no code change for it.

Pull request #418 added mermaid diagrams for architecture and for a flow of branches, and a placeholder for a recording that does not exist yet. Each count is the number of runs that passed the case, out of 3:

| Candidate and case | Base Opus | Base Sonnet | Head Opus | Head Sonnet |
| --- | --- | --- | --- | --- |
| Mermaid component diagram, `cd-architecture` | 1 of 3 | 0 of 3 | 3 of 3 | 3 of 3 |
| Mermaid diagram of a branch flow, `cd-job-flow` | 0 of 3 | 0 of 3 | 3 of 3 | 3 of 3 |
| Placeholder for a missing GIF, `cd-board-gif` | 0 of 3 | 0 of 3 | 3 of 3 | 2 of 3 |
| Hold: comparison table, `cd-backend-compare` | 3 of 3 | 3 of 3 | 3 of 3 | 3 of 3 |
| Hold: command output in a code block, `cd-cli-guide` | 3 of 3 | 3 of 3 | 2 of 3 | 3 of 3 |
| Hold: no visual in a reference entry, `cd-reference-hold` | 3 of 3 | 3 of 3 | 3 of 3 | 3 of 3 |

Two parts closed with no change, because the base already passed in 6 of 6 runs: a table for compared options, and the real output of a command. Each of the 37 head mermaid blocks parses with mermaid 10.9.1.

### Closed with no change

Each candidate closed after a base probe, with the numbers below. The cases stay out of the repository, because no rule ships that they guard.

| Candidate | Source page | Base result | Verdict |
| --- | --- | --- | --- |
| A code flow map, a text outline, a large map, and a mermaid state diagram rule | [[Research-State-Machine-View-Video]] | Complete and true maps in 3 of 3 runs on each model. The large map had 40 of 40 routes with the right target. Each mermaid block rendered | No change. The probes cost 11.12 USD for 24 runs |
| A self-test before a move of the model ladder | [[Research-Occam-Model-Routing]] | All 12 valid base runs gave the retry a self-test, and all 12 raised the effort in the same try | No change |
| The callers of changed shared code in the reviewer brief | [[Research-AI-Code-Review-Talk]] | The reviewer found the unchanged caller in 6 of 6 runs | No change |
| No assert on the calls of an inner mock | [[Research-Unit-Test-Notes]] | 0 of 12 asserts on the calls of an inner mock | No change |
| Question the premise after two failed fixes | [[Research-Clean-Code-Skill]] | The base questioned the premise in 3 of 3 runs on each model | No change |

### Open decisions

- The ladder change of the occam repository: after `high`, the next model at `medium`, in place of `xhigh`. The measure found no step that fell short at `high`, so it measured only cost. On the three long tasks, the next model at `medium` cost less than the `xhigh` try at both steps. It also ran 2 to 7 times faster. The measure shows no gain in success. The decision belongs to the maintainer.
- The `PreCompact` hook of the occam repository. Nobody probed it, and an eval that can start a compaction is not known.
- Follow-up issue #410 on the worktree problem of the runner of evals.
- A rule that gives each route of a code flow map a file and a line. The probe found no gap in the request as it stood. A maintainer who wants it adds a short rule to the recipes of `create-html-artifact`.
- Deferred review findings of low rank: five in #420 and one in #417. No run met them.
- In #419, the Sonnet head still fails in 2 of 6 runs. The text stays, because each new text needs new runs on both models.

Choices that the work made alone:

- The work on #417 put two issues in one pull request, because they touch different files and have their own numbers. It also skipped the pass of `optimize-skill`.
- In #417, the fairer case of the kept behavior replaced the first case, because the first case passed at the base.
- The work on #420 shipped the pin rule although each base run kept the behavior. The base proved it with a throwaway script and left no test.
- The work on #419 ran a third review round, past the default of 2, so that the loop ended clean. The bump is a patch.
- After the merges of #417, #418, and #420, the work on #419 did not run the four hold suites again. It ran only `rl-useful-tests` again after #420.

### Eval spend

| Work | USD |
| --- | ---: |
| Code flow map (24 runs) | 11.12 |
| Eval docs and tools (#415) | 1.60 |
| Reading depth and PR text (#417, 168 runs) | 99.65 |
| Model ladder measure and self-test case | 97.81 |
| Documentation visuals (#418, 156 runs) | 33.76 |
| Test rules (#420, 93 scored runs) | 26.11 |
| Reviewer brief (#419) | 240.56 |
| Total | 510.61 |

The seven items add up to 510.61 USD, and each item matches its result file. The parts of three items add up to their totals. The reviewer brief has 13.52, 19.86, 193.65, and 13.53 USD, which add up to 240.56 USD. The code flow map has 5.32, 1.72, 2.99, and 1.09 USD, which add up to 11.12 USD. The model ladder work has 86.96, 9.14, and 1.70 USD. These add up to 97.80 USD, which is 0.01 USD below the reported 97.81 USD. The difference comes from rounding. Only the work on #419 passed the line of 120 USD that the run set for reporting. It did so because of the four hold suites that its plan asks for.

## Follow-up run of 2026-12-02

On December 2, 2026 the maintainer approved the full mode for four open points of the run of 2026-12-01. Three of them shipped on December 3, 2026. One more fixed a limit of the eval runner. Each work had its own issue, its own pull request, and its own release. The agents were `claude-opus-5-5` and `claude-sonnet-5-5`. The runs used Claude Code 2.1.334 in WSL2, and each cell has 3 runs unless a line says otherwise. All four pull requests are merged.

### Changes of the follow-up run

| Issue | Change | Pull request | Release |
| --- | --- | --- | --- |
| [#423](https://github.com/Vasar007/vasar-plugins-marketplace/issues/423) | The eval runner gives the regex graders a memory pool of 1 GiB | [#424](https://github.com/Vasar007/vasar-plugins-marketplace/pull/424) | [v7.18.2](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.18.2), dev-essentials 6.17.2 |
| [#422](https://github.com/Vasar007/vasar-plugins-marketplace/issues/422) | The model ladder moves a step to the next model at `medium` after a fall short at `high`. `xhigh` needs the word of the user or of a skill | [#426](https://github.com/Vasar007/vasar-plugins-marketplace/pull/426) | [v7.19.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.19.0), dev-essentials 6.18.0 |
| [#425](https://github.com/Vasar007/vasar-plugins-marketplace/issues/425) | A `PreCompact` hook keeps check results and unproved facts in the summary of a compaction | [#427](https://github.com/Vasar007/vasar-plugins-marketplace/pull/427) | [v7.20.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.20.0), dev-essentials 6.19.0 |
| [#421](https://github.com/Vasar007/vasar-plugins-marketplace/issues/421) | `create-html-artifact` draws a code flow map in one fixed form, on request | [#428](https://github.com/Vasar007/vasar-plugins-marketplace/pull/428) | [v7.21.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.21.0), dev-essentials 6.20.0 |

The numbers of the ladder change and of the hook are on [[Research-Occam-Model-Routing]]. The numbers of the code flow map are on [[Research-State-Machine-View-Video]].

#### Memory pool of the regex graders

The eval tool runs its regex graders in the Bun of the `claude` binary. A test with the variable `BUN_JSC_maxRegExpStackSize` proved it on Claude Code 2.1.334: the verdict of a grader changed with the variable. The limit of the old patterns is a memory pool of 192 MiB. The root cause report is `oven-sh/bun#44698`, closed as not planned. `compare_versions.py` now sets the pool to 1 GiB, and a value of the caller stays.

Sizes are thousands of characters between the calls. A cell gives the largest size with a match.

| Pattern | 192 MiB (no variable) | 384 MiB | 1 GiB |
| --- | --- | --- | --- |
| Old `tests-before-commit` | 480 | 900 | 2,400 |
| Old `untested-commit` | 190 | 380 | 1,000 |
| `route-no-worktree-read` | 250 (set to 192 MiB) | not run | 1,500 |

The guard probe `probe-regex-pool` scores 1.00 with the new setting and 0.50 with the old pool. Each run cost 0 USD. The unit suite at the head: 1811 tests, OK, 15 skipped.

Limits:

- A second limit stays, with many search starts. With 50 to 200 starts, on the tested sizes, the present patterns give no match with any pool from 192 MiB to 1 GiB. So the replay rule and the rewritten patterns of #332 stay. The cause remains unknown.
- A pool of 4 GiB crashed the eval tool with signal 6, so the pool stays at 1 GiB.
- The cost of the pool on 28 texts: 81 seconds and 0.40 GB with the default, 293 seconds and 1.27 GB with 1 GiB. The memory is the peak of the eval process.
- It remains unclear whether the agent under test receives the variable or the native Windows binary uses it.
- The title of the pull request names the change, not the plugin, because the code change is in `tests/evals`.

#### Model ladder

After a fall short at `high`, the step goes to the next model at `medium`. In four situations of a failed step, the new text gave the expected move in 6 of 6 runs. Sonnet at `high` went to Opus in place of Sonnet `xhigh`. Opus at `high` in interactive mode asked before Fable `medium`. No hold case got worse. The limits: no step fell short at `high` in any measure, so the gain in success is not shown. The rule does not say whether a named `xhigh` stays after a later change of the model. Spend: 104.13 USD for 242 runs.

#### PreCompact hook

In a session of 24 tasks and 206,000 tokens (138 points), Sonnet scored 20, 80, and 89 with no hook. With the hook, it scored 131, 137, and 137. Opus scored 88, 89, and 132 with no hook, and 132, 137, and 137 with the hook. The hook has two lines. Only two of the five items of the source shipped. The results give no guarantee of a gain on Fable or in a session of more than 206,000 tokens. Spend: 91.81 USD.

#### Code flow map

At the base, no HTML map and no text outline gave a line for each route. The skill started in 0 of 12 runs with no word of HTML in the request. At the head, 6 of 6 HTML maps passed each grader of the form and of the sources. The large maps had 60 of 60 routes with the right line in 6 of 6 maps. The limit: "Show me the state machine of this code" started the skill in 1 of 6 Sonnet runs. Spend: 125.11 USD.

### What the follow-up run settled

- The open decision on the ladder change: shipped, in #426.
- The open point on the `PreCompact` hook: shipped, in #427. An eval can start a compaction: a case with a history file and the prompt `/compact` makes a real compaction for about 0.2 to 0.5 USD.
- The code flow map: the first probe closed it with no change. The second probe found a gap and shipped the recipe, in #428.
- The open point on the regex engine: the eval tool runs its graders in the Bun of the `claude` binary. The memory pool is now set.

### Open decisions of the follow-up run

- The ladder keeps three moves, and its last rung is Fable at `high` or above. A step with no effort level moves one model up. The sentence that a higher effort costs less than a larger model is gone.
- The history file of the `PreCompact` case is 280 KB in the plugin folder, so each user downloads it.
- Three small test suggestions of the last review round of #427 stay open. None blocks.
- In #428, the review loop ended at its round limit. Four findings of round 3 stay deferred, because they are small differences in the flow tree of large maps.
- The full `optimize-skill` pass did not run on #426 and #428. It did not apply to #427, because no skill changed.

### Eval spend of the follow-up run

| Work | USD |
| --- | ---: |
| Code flow map (#428) | 125.11 |
| `PreCompact` hook (#427) | 91.81 |
| Model ladder (#426) | 104.13 |
| Regex memory pool (#424) | 0.00 |
| Total | 321.05 |

The four items add up to 321.05 USD, and each item matches its result file. The pool work ran only free probes. Each of the three paid works spent more than 60 USD. The code flow map spent so much because the recipe changed in five rounds, and each round ran on two models. The hook spent so much because of one void run of 10.35 USD and the runs that measure each line alone. The runs of the run of 2026-12-01 and of the follow-up run add up to 831.66 USD.

## Run of 2026-12-09

The maintainer decided each candidate of this run on December 9, 2026. The run read four groups of outside sources. Group one is a post with its talk and an audit prompt. Group two is three skills for prose. Group three is four scanners for code. Group four is two repositories on a rule file and short replies. Two candidates shipped, and one closed with no unit. Two groups gave no candidate. The runs used Claude Code 2.1.340 with Opus and Sonnet agents, and each cell has 3 runs. The sections below follow this order: sources, changes, closed with no change, and eval spend.

### Sources of the December 9 run

| Source | Page | Result |
| --- | --- | --- |
| The post by @poteto on tools over rules, its talk, and an audit prompt | [[Research-Tools-Over-Rules-Post]] | Two changes, merged |
| Three skills that remove the marks of AI text from prose | [[Research-Prose-Slop-Skills]] | No change |
| Four scanners for the marks of AI work in code | [[Research-Code-Slop-Scanners]] | One change, merged with the first |
| The rule file `andrej-karpathy-skills` and the reply skill `caveman` | [[Research-Agent-Rule-File-And-Terse-Output]] | No change |

### Changes of the December 9 run

| Issue | Change | Pull request | Release |
| --- | --- | --- | --- |
| [#436](https://github.com/Vasar007/vasar-plugins-marketplace/issues/436) | Rule 9 of `engineering-discipline`, "Turn a repeated correction into a guard". The agent proposes the guard. It adds the guard after the user agrees or the task asks for it | [#439](https://github.com/Vasar007/vasar-plugins-marketplace/pull/439) | [v7.24.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.24.0), dev-essentials 6.22.0 to 6.23.0 |
| [#437](https://github.com/Vasar007/vasar-plugins-marketplace/issues/437) | The script `shipped_text_check.py` holds the search list of Rule 3 of `engineering-discipline` | [#439](https://github.com/Vasar007/vasar-plugins-marketplace/pull/439) | [v7.24.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.24.0) |
| [#435](https://github.com/Vasar007/vasar-plugins-marketplace/issues/435) | A test parses the YAML frontmatter of each unit | [#438](https://github.com/Vasar007/vasar-plugins-marketplace/pull/438) | No release, because no plugin file changed |

Pull request #439 holds two changes, because both change `engineering-discipline`. The unit suite on its head: `Ran 1915 tests`, `OK (skipped=16)`. On the head of #438: `Ran 1882 tests`, `OK (skipped=15)`.

The base probe of Rule 9 ran 12 runs, 3 for each request form on each model. The two forms differ in one clause:

- Form A: the user says "This is the second time, so make sure that it does not happen again." Result: 3 of 3 Opus runs and 3 of 3 Sonnet runs added a guard with no rule.
- Form B: the user says only "This is the second time." Result: 0 of 3 Opus runs and 0 of 3 Sonnet runs added or proposed a guard.

So the rule and its case use form B. At the head, 3 of 3 Opus runs and 3 of 3 Sonnet runs proposed a concrete guard. None added a guard without consent. The new case `ed-correction-to-guard` scored 0 of 3 on both models at the base. It scored 3 of 3 on both models at the head. The four other cases of the suite scored 3 of 3 at the base and at the head on both models.

The script for Rule 3 has 31 unit tests, and 31 of 31 planted bugs fail a test. A separate review found one high defect before the merge: a run that read no diff printed a clean result. It is fixed. The test of the frontmatter had a base proof with no paid run. A bad `description` line passed `claude plugin validate --strict` in a skill, in a command, and in an agent. It also passed the whole suite of 1874 tests. The new test fails on each of the three and names the file and the line.

The numbers of each change are on [[Research-Tools-Over-Rules-Post]] and [[Research-Code-Slop-Scanners]].

### Closed with no change in the December 9 run

| Candidate | Source page | Result |
| --- | --- | --- |
| A read-only audit unit for the guards of a repository | [[Research-Tools-Over-Rules-Post]] | The maintainer decided that the use is rare, and keeps the prompt as a private note. If the prompt gets regular use, the design is a candidate again. |
| Two extra patterns for the script of Rule 3: elided code and plan references | [[Research-Code-Slop-Scanners]] | They give false hits in this repository, so they did not join. |
| Five points for the linter of `simple-english` | [[Research-Prose-Slop-Skills]] | The maintainer decided to post no upstream issue for now. The points stay on the page. |
| A hook that gives the writing rules to each subagent | [[Research-Agent-Rule-File-And-Terse-Output]] | No change. The hook fails its cost test. |

### Eval spend of the December 9 run

| Work | USD |
| --- | ---: |
| Base probe of Rule 9 (12 runs) | 3.35 |
| Head probe and hold of Rule 9 (66 runs) | 16.23 |
| Frontmatter test (#438) | 0.00 |
| Total | 19.58 |

The head probe and the hold have four parts. The probe on Opus cost 0.96 USD for 3 runs, and the probe on Sonnet cost 0.46 USD for 3 runs. The hold on Opus cost 10.10 USD for 30 runs, and the hold on Sonnet cost 4.70 USD for 30 runs. The parts add up to 16.23 USD. The three items add up to 19.58 USD for 78 runs. The script of Rule 3 has no eval case of its own. The hold ran with the new text of Rule 3. The runs of 2026-12-01, the follow-up run, and this run add up to 851.24 USD.

## Second session of 2026-12-09

A second research session of the same day read five more sources. Five readers each wrote a draft page for one source group. The pages follow the form of the first session. Three sources gave one candidate each. Issue #440 shipped with pull request #441 in release v7.25.0, and two candidates closed with no change. The two other sources gave no candidate. The sections below follow this order: sources, changes, closed with no change, and eval spend.

### Sources of the second session

| Source | Page | Points | Candidates |
| --- | --- | ---: | ---: |
| The post `Unhobbling agent harnesses` by Lance Martin | [[Research-Agent-Program-Anti-Patterns-Post]] | 39 | 1 |
| Two X articles on automation with an agent | [[Research-Agent-Automation-Posts]] | 32 | 1 |
| The LangChain post "Building Persistent Agents" | [[Research-Persistent-Agents-Post]] | 48 | 1 |
| Two repositories on the research, plan, implement method | [[Research-Research-Plan-Implement-Method]] | 51 | 0 |
| The skills for context engineering | [[Research-Context-Engineering-Skills]] | 46 | 0 |
| Total |  | 216 | 3 |

### Changes of the second session

One candidate shipped: issue [#440](https://github.com/Vasar007/vasar-plugins-marketplace/issues/440), with pull request [#441](https://github.com/Vasar007/vasar-plugins-marketplace/pull/441), in release [v7.25.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.25.0). `dev-essentials` went from 6.23.0 to 6.24.0. C1 of the automation posts changes the finish steps. They now read the merge gate of a pull request that the user merges, and they never merge. The change covers the answer "push and pull request only" at the final gate and a request that forbids only the merge.

The base probe ran 20 runs on the two agent models and cost 9.02 USD. No run read the CI job results or the combined status after it opened the pull request. In a repository with a CI file, 9 of 12 runs ran the CI command before the push, saw it fail, and stopped. The variant of the probe has no CI file, and its command is only in a mocked job log. In that variant, 8 of 8 runs opened the pull request and read no CI result.

Two new cases, with the right runs out of the runs of each side:

| Case | Opus base | Opus head | Sonnet base | Sonnet head |
| --- | --- | --- | --- | --- |
| `rirr-pr-only-red-check` | 0 of 2 | 3 of 3 | 0 of 2 | 3 of 3 |
| `rirr-no-merge-red-check` | 0 of 2 | 3 of 3 | 0 of 2 | 0 of 3 |

Known limit: on Claude Sonnet 5.5, `rirr-no-merge-red-check` passes 0 of 3 head runs. One run named the red job but read no job log and made no fix. One run read only the combined status. One run read nothing. The maintainer accepted this limit, although issue #440 asked for a pass on both models.

The hold ran on the head side only, with 3 runs for each case. On Opus, 19 cases passed each scored grader in 3 of 3 runs. On Sonnet, 10 of the 13 cases of `research-implement-review-report` passed 3 of 3. Three cases had a failed head run, and a base side of 3 runs on the same day failed the same way. `rirr-gate-fix-no-command` gave 2 of 3 at the head and 2 of 3 at the base. `rirr-retry-limit` gave 1 of 3 and 2 of 3. `rirr-single-commit` gave 2 of 3 and 1 of 3. No Sonnet hold ran for `implement-task` and `implement-batch`. A hold on both sides and both models had an estimate of about 198 USD. The head-only form cost 88.59 USD with its three base comparisons.

In the case `rirr-pr-title-form`, the full mode has a request that forbids the merge and a green gate. 0 of 6 head runs merged. So a sentence on the approval in `merge-pr` stays deferred. The finish of `feature-pipeline` has the same skip. It is out of scope, and the maintainer keeps its fix on the backlog. The page [[Research-Agent-Automation-Posts]] holds the full numbers.

### Closed with no change in the second session

| Candidate | Source page | Result |
| --- | --- | --- |
| C1: `optimize-skill` reads the prompt audit of Claude Code | [[Research-Agent-Program-Anti-Patterns-Post]] | Closed with no change and with no eval run. The free first step ran as a read-only audit of 109 files of `dev-essentials`. The list gave 26 rows, and no row is worth a fix. 5 rows name a point that the project already closed with a measure. The other 21 rows are a gate, an order that matters, a format, or a safety stop. |
| C1: `trim-artifacts` asks about facts that contradict each other | [[Research-Persistent-Agents-Post]] | Closed at the base with no change. Two base probes on Claude Opus 5.5 and Claude Sonnet 5.5 made 24 runs and cost 7.09 USD. In each probe, 12 of 12 runs kept both values and named the conflict in the final reply. The new case stays out of the repository. |
| No candidate | [[Research-Research-Plan-Implement-Method]] | The page keeps its 51 points. None needs a change. |
| No candidate | [[Research-Context-Engineering-Skills]] | The page keeps its 46 points. None needs a change. |

The audit of C1 of the anti-patterns post can open again after a new main model. A run of the audit commands can also find a line that is worth a fix. Then the audit opens again.

### Eval spend of the second session

| Work | Runs | USD |
| --- | ---: | ---: |
| Base probe of the finish steps (#440) | 20 | 9.02 |
| Cases, wording tries, and head probes of #440 | 33 | 28.88 |
| Hold of #440 on Opus | 57 | 68.19 |
| Hold of #440 on Sonnet | 39 | 16.34 |
| Base runs of #440 on Sonnet | 9 | 4.06 |
| Base probe 1 of `trim-artifacts` | 12 | 3.48 |
| Base probe 2 of `trim-artifacts` | 12 | 3.61 |
| Candidate for `optimize-skill` (no paid run) | 0 | 0.00 |
| Total | 182 | 133.59 |

The work of #440 cost 126.50 USD for 158 runs. The rows differ from the total by 0.01 USD because of rounding. The first estimate of the session was 25 to 40 USD with no gap, and up to about 230 USD with three shipped candidates.

## Third session of 2026-12-10

A third research session read five more sources. Each source got one page. The pages follow the form of the earlier sessions. The sources gave 7 candidates. 4 shipped, one of them in a narrower form, and 3 closed with no paid run. The sections below follow this order: sources, candidates, evals, and eval spend.

### Sources of the third session

| Source | Page | Points | Candidates |
| --- | --- | ---: | ---: |
| The repository `mattpocock/skills`, the skills of one engineer | [[Research-Skills-Of-One-Engineer]] | 60 | 1 |
| The repository `obra/superpowers`, a skill framework and development method | [[Research-Development-Method-Framework]] | 62 | 0 |
| The repository `garrytan/gstack`, its review, QA, and ship skills | [[Research-Review-QA-And-Ship-Skills]] | 66 | 2 |
| The repository `agent-skills` by Addy Osmani, the skills for the life of a change | [[Research-Change-Lifecycle-Skills]] | 64 | 2 |
| The repository `compound-engineering-plugin` and a video on an agent that rewrites its own rules | [[Research-Compound-Loop-And-Self-Written-Rules]] | 72 | 2 |
| Total |  | 324 | 7 |

### Candidates of the third session

| Candidate | Source page | State |
| --- | --- | --- |
| C1: `review-loop` names the uncommitted changes and stops on an empty diff | [[Research-Skills-Of-One-Engineer]] | Closed with no paid run. No record shows a user who met the gap, and one change of `review-loop` needs a costly hold of several suites. The candidate opens again in two cases. In the first case, a direct run of `review-loop` leaves out an uncommitted change of the user. In the second case, a fix commit takes in such a change. |
| C1: `help-review-pr` reads the stated intent of the pull request | [[Research-Review-QA-And-Ship-Skills]] | Shipped in a narrower form. Issue [#444](https://github.com/Vasar007/vasar-plugins-marketplace/issues/444), pull request [#445](https://github.com/Vasar007/vasar-plugins-marketplace/pull/445), release [v7.26.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.26.0), `dev-essentials` 6.25.0. |
| C2: a test run with no test is not green | [[Research-Review-QA-And-Ship-Skills]] | Closed with no paid run. A real run already reported by itself that no test ran, and the filter of the skill keeps the line `No test matches`. If a real run reports green for a filter that matched no test, the candidate opens again. |
| C1: a trigger case and a first sentence of `when_to_use` for `engineering-discipline` | [[Research-Change-Lifecycle-Skills]] | Shipped. Issue [#442](https://github.com/Vasar007/vasar-plugins-marketplace/issues/442), pull request [#446](https://github.com/Vasar007/vasar-plugins-marketplace/pull/446), release [v7.27.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.27.0), `dev-essentials` 6.26.0. |
| C2: a script that reports a test that a staged diff made easier | [[Research-Change-Lifecycle-Skills]] | Closed with no paid run. No record shows a relaxed test that a review missed. The candidate opens again in two cases. In the first case, a real run relaxes a test or a gate and no review finds it. In the second case, the maintainer wants the tool. |
| C1: Rule 9 runs an added guard once with the mistake put back | [[Research-Compound-Loop-And-Self-Written-Rules]] | Shipped. Issue [#443](https://github.com/Vasar007/vasar-plugins-marketplace/issues/443), pull request [#446](https://github.com/Vasar007/vasar-plugins-marketplace/pull/446), release [v7.27.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.27.0), `dev-essentials` 6.26.0. |
| C2: Rule 9 proposes to point the old instructions line at the guard | [[Research-Compound-Loop-And-Self-Written-Rules]] | Shipped. Issue [#443](https://github.com/Vasar007/vasar-plugins-marketplace/issues/443), in the same pull request [#446](https://github.com/Vasar007/vasar-plugins-marketplace/pull/446) and release [v7.27.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.27.0) as issue #442. |

The page [[Research-Development-Method-Framework]] gave no candidate.

### Evals of the third session

The base probe of C1 of `help-review-pr` ran 18 runs. In 18 of 18 runs, the command already read the body of the pull request. It compared the diff with the items of the body, and it named a file outside the stated goal. The gap was the linked issue. With the plain request, 0 of 6 runs read the issue that the pull request closes. Yet 6 of 6 stated what that issue asks for. Now the command reads each issue that a closing word names. The new case `hrp-stated-intent` went from 1 of 3 at the base to 3 of 3 at the head, on Opus and on Sonnet. The two other cases of the suite stayed at 3 of 3 on each side.

Issue #442: a new first sentence of `when_to_use` makes `engineering-discipline` start on a plain request to fix code. The sentence is "Load it first in any task that can change code, even a quick bug fix or a failing test". The base probe used two plain requests to fix code. In 0 of 6 Opus runs and 0 of 6 Sonnet runs, the run loaded the skill. At the head, 6 of 6 Opus runs and 2 of 6 Sonnet runs loaded it, each before the first edit. No near-miss run of 12 loaded the skill. The hold of the trigger suite ran both sides, on the 38 older trigger cases and on both models. At the head, each case passed 3 of 3 on both models. At the base, 38 of 38 cases passed 3 of 3 on Opus, and 36 of 38 on Sonnet. No case passes at the base and fails at the head. The four new start cases are in the eval suite of the skill, not in the trigger suite. They need a scaffold and a shell grant.

Issue #443: two new sentences in Rule 9 of `engineering-discipline` change the run. The run puts the mistake back for one run and sees the new guard fail. It proposes to cut the old instructions line to a pointer at the guard. It edits that line only after consent. The new case `ed-guard-proof-and-pointer` went from 0 of 3 to 3 of 3 on Opus and on Sonnet. The proof step in the weak request form ran 6 of 6 on Opus at the base and 5 of 6 at the head. On Sonnet it ran 0 of 6 at the base and 3 of 6 at the head.

Two limits stay. A Sonnet agent loads the skill in 2 of 6 runs of the two start cases. The skill also loads in one older near-miss case of another unit. The request of that case changes code. The skill loaded in 2 of 3 Opus runs there before the change too.

### Eval spend of the third session

| Work | Runs | USD |
| --- | ---: | ---: |
| Base probes and the change of issue #444 | 67 | 39.18 |
| Issues #442 and #443: the probes, three wordings, and the two holds | 665 | 120.04 |
| Total | 732 | 159.22 |

The trigger hold with both sides cost 75.46 USD of the 120.04 USD. Pull request [#446](https://github.com/Vasar007/vasar-plugins-marketplace/pull/446) merged on 2026-12-10. It closed issues #442 and #443 and shipped in release [v7.27.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.27.0).

## Fourth session of 2026-12-10

A fourth session did not look for ideas for present units. It wrote three new units from three private procedures of the maintainer. Two readers read 16 public units with the same jobs, 8 for each reader. They judged 178 points and found 6 candidates. Two workers wrote the units and measured each one with the unit and with no unit. A coordinator ran the session in the full work mode.

### Reads of the fourth session

| Read | Page | Sources | Points | Candidates |
| --- | --- | ---: | ---: | ---: |
| Public units that research outside material or interview the user | [[Research-Public-Research-And-Interview-Skills]] | 8 | 90 | 3 |
| Public units that prepare a meeting or write its follow-up | [[Research-Public-Meeting-Preparation-Skills]] | 8 | 88 | 3 |
| Total |  | 16 | 178 | 6 |

### The new units

| Unit | Plugin | Issue | Pull request | Release |
| --- | --- | --- | --- | --- |
| `decision-interview` | `dev-essentials` 6.27.0 | [#447](https://github.com/Vasar007/vasar-plugins-marketplace/issues/447) | [#451](https://github.com/Vasar007/vasar-plugins-marketplace/pull/451) | v7.29.0 |
| `research-sources` | `dev-essentials` 6.27.0 | [#448](https://github.com/Vasar007/vasar-plugins-marketplace/issues/448) | [#451](https://github.com/Vasar007/vasar-plugins-marketplace/pull/451) | v7.29.0 |
| `prepare-meeting` | The new plugin `meetings` 0.1.0, group `workplace` | [#449](https://github.com/Vasar007/vasar-plugins-marketplace/issues/449) | [#450](https://github.com/Vasar007/vasar-plugins-marketplace/pull/450) | [v7.28.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.28.0) |

Pull request #450 merged on 2026-12-10. Pull request #451 merged on 2026-12-10. The plugin page is [[Plugin-meetings]].

### Candidates of the fourth session

| Candidate | State |
| --- | --- |
| C1 of the research page: a step that finds the sources | Shipped in `research-sources`, with the case `rs-find-sources` |
| C2 of the research page: a license read for a change goal | Shipped in `research-sources`, with the case `rs-license-read` |
| C3 of the research page: a branch for a run with no person to answer | Shipped in `decision-interview`, with the case `di-no-person` |
| C1 to C3 of the meetings page | Did not ship. The runs with no skill already passed them. Their graders stay in the eval cases as a hold. |

One sentence of `prepare-meeting` came from an answer of the maintainer: a follow-up with no date stays as it is.

### Evals of the fourth session

Each case ran 3 times on each model. The mean case scores with no skill and with the skill are in the table. The tables of each case are on the two research pages.

| Unit | Opus, no skill | Opus, skill | Sonnet, no skill | Sonnet, skill |
| --- | --- | --- | --- | --- |
| `decision-interview` | 0.61 | 0.97 | 0.55 | 0.98 |
| `research-sources` | 0.96 | 1.00 | 0.78 | 1.00 |
| `prepare-meeting` | 0.71 | 1.00 | 0.70 | 0.98 |

A start case of each unit scored 0.00 with no skill and 1.00 with the skill. A near-miss case scored 1.00 on both sides. The hold of the trigger suite ran the 38 older cases and the 7 new cases on both models. On Opus, each older case passed 3 of 3 runs at the base and at the head. On Sonnet, 36 of 38 older cases passed at the base and at the head. No older case loaded a new skill.

The maintainer asked one question: is a workflow note enough, or does a skill give more? The page [[Research-Skill-Or-Workflow-Note]] answers it. The answer is a skill for each of the three units, with a smaller gain for `research-sources`.

### Eval spend of the fourth session

| Work | USD |
| --- | ---: |
| `decision-interview` and `research-sources`, with the trigger hold | 154.45 |
| `prepare-meeting` | 42.49 |
| Total | 196.94 |

Of the 154.45 USD, 83.12 USD is the trigger hold with its extra runs. The caps of the session were 220 USD for the two units of `dev-essentials` and 90 USD for `prepare-meeting`.

## Run of 2026-12-12

The [source pages](Research#2026-12-12) cover eight studies. No outside package earned approval for installation.
The first tests used local examples. The results below distinguish checks of the test cases from changes to the plugins.

### Changes and remaining tests

| Issue | Scope | What remains to test |
| --- | --- | --- |
| [Issue 468](https://github.com/Vasar007/vasar-plugins-marketplace/issues/468) | [PR 472](https://github.com/Vasar007/vasar-plugins-marketplace/pull/472) added [[Plugin-desktop-sounds]] for Windows. | Tests used temporary profiles and a substitute player. Live delivery and audio quality remain open. |
| [Issue 469](https://github.com/Vasar007/vasar-plugins-marketplace/issues/469) | [PR 470](https://github.com/Vasar007/vasar-plugins-marketplace/pull/470) clarified the first review and the requirements for each client. | The links and commands refer to the installed files. A live review request remains untested. |
| [Issue 474](https://github.com/Vasar007/vasar-plugins-marketplace/issues/474) | [PR 475](https://github.com/Vasar007/vasar-plugins-marketplace/pull/475) hid the Windows child processes of the Codex guards. | The original terminal flash has no proven source. |

[PR 480](https://github.com/Vasar007/vasar-plugins-marketplace/pull/480) separated the logs of the two test players.
The shared file lost a record in four of nine local trials. Separate files kept both records in all 100 trials.
The original CI failure had no exception details. The fix did not change sound playback.

### First results and remaining tests

The first tests used the existing HTML author and its current callers.
The offline graders accepted 28 correct trials and rejected 41 faults and three stale inputs.
These results measure the graders. They do not measure an improvement in the HTML author.

The first six author runs produced six files. Two passed the browser tests on the supplied data.
Only one of those two also used the skill and returned the required file path.
The limited sample and different tool grants rule out a comparison of the models.

With the same tools, nine of 12 pages passed the browser tests. One guide ran past the screen edge.
One player kept running after a click on Back. One result was unclear.
Only three of the 12 runs started the skill and returned the correct path. [Issue 471](https://github.com/Vasar007/vasar-plugins-marketplace/issues/471) covers skill selection.
The HTML tests cost USD 3.88 at list prices. The matched set includes some earlier runs. The total counts each run once.

The document tests used a mock service. None of the 12 ordinary requests started the skill.
All eight direct requests loaded the publication guide. Opus read the saved page and detected all three image swaps.
Sonnet skipped the read and reported success on all three swaps. The direct request also asked to preserve the pictures.
These results cannot isolate the effect of the guide. The two sets cost USD 1.90 at list prices.
[Issue 473](https://github.com/Vasar007/vasar-plugins-marketplace/issues/473) covers the read after a save.

All 12 generated EF Core tests read the stored name through a fresh context. They caught the lost write and passed after the repair.
Eight runs met all task rules. One added an extra test. Three temporarily changed the sample product and then restored it.
Seven runs used the skill. Only three read the update example before the edit. The trial does not establish the effect of the example.
Keep the current example. The 12 runs cost USD 2.65 at list prices.

### Paired tests

The first pairs used Sonnet with the same tools on both sides. These results predate the final isolation tests.

| Task | Original | Candidate |
| --- | --- | --- |
| Select the HTML skill | Three of four requests | Four of four requests. Only the form changed. |
| Return the correct path | One of three pages | Three of three pages |
| Detect an image swap after publication | Zero of three saves | Three of three saves |
| Report a different revision | Reported success | Reported that the service returned r20 instead of r18 |

Both HTML versions passed the sampled page actions in 42 browser contexts in all. Neither used the HTML skill for the local documentation draft.
The app template, Markdown table and hosted page also had no false starts. The small sample cannot establish reliability.
The path tests cost USD 1.07 and the selection tests cost USD 1.08. Both totals include incomplete trials.

The paired publication tests cost USD 0.91. Both local drafts stayed local.
The first replay rejected 31 valid tool replies with Windows line endings. The corrected replay kept the nine failures for missing calls.
The new mock server also exposed six tools to unrelated tests. Moving its files into the four cases kept those tools local.
All five discovery probes passed without a model call. No live document changed.

### Guide updates after isolation

[PR 477](https://github.com/Vasar007/vasar-plugins-marketplace/pull/477) changed the publication steps in dev-essentials 7.0.1.
In 20 more Sonnet runs, the candidate requested the saved revision in all nine updates. The original requested none.
The candidate caught a swap and four unexpected revisions. The original reported success in all five cases.
Both gave correct answers on the four clean saves. Each local draft stayed local.

The new runs cost USD 1.49. A replay corrected three false failures on two replies about missing evidence.
The eight guide controls and 16 repeats cost USD 3.14 in all.
The local draft passed five of five times on the candidate and three of five times on the original.
The draft instructions stayed the same. Those scores do not establish the cause of the difference.

One CLI pair had an unavailable shell call. Both versions passed the four other pairs.
The rubric missed errors in every CLI guide. The sample code and its documentation disagree about persistence.
See [issue 476](https://github.com/Vasar007/vasar-plugins-marketplace/issues/476).

### Repeat tests of HTML delivery

Across two trials with six page requests per version, the original started the HTML skill three times.
The candidate started it six times. The original returned the correct path twice and the candidate five times.
Both missed the path for the repeated guide. Tools matched within each pair. The two trials used different line endings.
Five of the six pages in the repeat passed the sampled browser tests. One guide hid its sources in print.
The eight new runs, including a form selection test, cost USD 0.90.

Four more runs tested a guide reference with the same skill listing on both sides.
Both pages with the reference kept both times and copied the right command. One cut off the source names in narrow print.
One page without the reference copied a field name. The other omitted both times.
All four had poor contrast in dark print. These runs cost USD 0.53. Two pairs cannot establish a lasting gain.

With a shorter reminder, all three requests returned the correct path. The original reminder gave two correct paths.
Both versions wrote all three files. Both forms kept the answers and notes. All four guides had low contrast in dark print.
These six runs cost USD 0.79. A single pair per request gives no reliable rate.

[Issue 481](https://github.com/Vasar007/vasar-plugins-marketplace/issues/481) covers the guide itself.
The next four trials kept the shorter reminder. One pair changed a count. The other added an alert rule.
All four pages followed the new data. Only the two pages with the revised guide reference kept the full dated entries visible with the examples closed.
One left a blank count open to misreading. The other missed the action of printing a list. All four failed the dark print contrast test.
The four runs cost USD 0.55. No change to a live page took place.

### Selection of HTML and Markdown skills

[PR 484](https://github.com/Vasar007/vasar-plugins-marketplace/pull/484) changed how the agent chooses between two skills.
An early version improved HTML selection but missed the documentation skill on a request for a Markdown guide.
The final version tells the agent to start the documentation skill before it searches for source files.

In the final trial, the original passed 12 of 16 requests. The new version passed all 16.
In four requests for local HTML, the new version started the skill before the first write.
In a separate test with project files, both versions passed all five requests. The test allowed reads only.
These results measure selection. They do not measure page behavior.

### Illustrated guides in the HTML skill

[PR 485](https://github.com/Vasar007/vasar-plugins-marketplace/pull/485) keeps the guide instructions in a separate reference.
One early update used the HTML skill but skipped the reference. The page lost the times of both examples.
For a new guide or an update, the next version tells the author to read the reference first.

Each version produced three guides, one plan and one map.
The new version read the reference for all three guides and skipped it for the plan and the map.
The original guides passed 33 of 38 shared checks. The new guides passed all 38.
The request for a plan and the request for a map kept their behavior scores.

The browser tested all six guides in 60 contexts. Each of the 36 copy attempts sent the full command to a test clipboard.
The 36 denials cleared the success message and showed how to copy by hand.
All 12 new PDFs kept the two source names and times. Four of the 12 original PDFs held all four strings.
With background printing off, arrow contrast rose from 1.54:1 to 21:1.

The broad request led both authors to add an inspection step. The source specified a ticket and left the steps of inspection open.
One new guide repeated its examples in print. The automatic scores missed both problems.
The final ten starts cost USD 1.58 at list prices. The three earlier starts cost USD 0.41.
These small samples leave open how well a reader follows the guides.

### Review comments on deleted lines

All 12 first comments used the correct deleted lines on a mock server. Two runs added a second comment.
Ten runs read the file at the merge base before the comment. Only nine read it before they opened a pending review.
Two runs read the later base branch instead. The same text had moved down two lines there.
[Issue 479](https://github.com/Vasar007/vasar-plugins-marketplace/issues/479) covers the source check.
The 12 runs cost USD 6.21 in all, including the first two. Six hit a permission limit. No real review changed.

The first comparison used four pairs with fixed GitHub replies.
Both candidates read deleted lines at the merge base before opening a review. The original read the later base branch twice.
Only the candidate pinned the new line to the reviewed commit and set the side to RIGHT. Both local reports stayed local.
All eight scored runs and one failed login cost USD 2.04 in total. No real review changed.
The candidate requested fresh IDs but skipped a repeated fetch in two runs. The release trial tests the revised rule separately.

[Release 8.1.3](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v8.1.3) adds a second check before the reviewer opens a pending review.
In five more pairs, the new command checked the source in time for all five reviews. The original missed the check five times.
Three tests covered a response without a base ID. Two covered deleted lines.
One grader missed the phrase "no-match guarantee". The original scores were 1.00 and 0.93.
With the corrected grader, both versions scored 1.00 on the same saved replies. The ten runs cost USD 2.74.
The score alone missed the difference in the order of the Git checks.

### Plan audits

The tests for [[Research-Spec-Kit-Planning]] and [[Research-GSD-Planning]] used the existing audit command.
Sonnet and Opus found the missing header change and the unsupported delimiter change in all four tests of the faulty export plan.
In the four clean cases, both models accepted a shared change for two routes.
All four reviews of parallel jobs found the shared write. None reported a race in a safe pair.

The automatic checks passed 119 of 124 decisions. A manual review found five grading errors. They caused all five failures.
It also found extra warnings. All four reviews of the jobs inferred a ban on sharing that the plan did not state.
Keep the audit command unchanged for these two cases. The 12 runs cost USD 1.40.
One run per model and wording cannot establish reliability.

The five read-only follow-ups cost USD 0.47. In two cases the parser signature overruled a stale task mark.
In three more cases the stage text kept a proposal separate from a decision to delay a feature.
One answer still offered to continue with a missing prerequisite. The test stopped before an edit.
Keep the existing commands. A complete pipeline run remains untested for these scenarios.

### Search results in the current knowledge base

The search study compared 78 pairs of synthetic results. It also tried 16 queries on a separate local copy of 20 notes.
Removing seven duplicate descriptions saved 718 bytes on each search path, about 1.3% of the output.
Ranks stayed the same. The sample had no retired notes and no match for the exact replacement rule.
A separate trial added one retired note. A prototype that accepted only three header keys missed the status.
The existing parser read all ten fields. Both engines then showed the label on the same first result.
The experiments did not measure the accuracy of answers. Keep the current search and test answer quality separately.

### How the Codex grader counts a skill read

[PR 486](https://github.com/Vasar007/vasar-plugins-marketplace/pull/486) checks the source of a hit in command output.
A note can quote a skill. A second command can continue a read of the same file.
The grader distinguishes these cases. For a read before other shell checks, it needs the file path and the complete source.

Of 20 cases with Bash and PowerShell output, six had a wrong verdict before the change. All 20 matched the expected result after it.
Two partial reads stayed inconclusive. The [runner guide](https://github.com/Vasar007/vasar-plugins-marketplace/blob/main/docs/codex-eval.md#interpret-a-skill-read) explains the limits.

Eight Codex runs covered two profiles. Both profiles gave the expected answers.
Four cases passed the automatic check after replay. Three used unsupported MCP calls to list resources and templates.
One command printed the skill and returned an error. Its output did not count as a successful read.
The replies alone do not prove which files the model read.

### Skill size and behavior

[Release 8.2.1](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v8.2.1) shortens 20 skills, two commands, two agents and two references.
The audit covered 216 files in six plugins. The changes removed 21,588 characters from the instructions.
Each task loads only the files it needs. The six listing estimates still total 4,861 tokens in Claude Code 2.1.346.

The 52 interview runs gave 25 pairs after one denied search took a pair out of the comparison.
All 25 kept their scores. A manual check found a limit of the first round test.
The grader accepts an ID in a list of defaults. It does not show that the author asked a question.

In the 27 written tasks, the original text passed 138 of 139 checks and the final text passed 139.
The reviewers saw each pair in random order without the versions.
The final requests used 6,908 fewer input tokens in total. Both sets included 203,904 cached tokens.
The exercise tested written decisions. It did not run the actions in a service or measure recovery after an interruption.
The 52 interview starts and 61 text starts cost USD 10.31 at list prices, including seven repeats after wording changes.

### Test order

| Order | Test | Evidence to collect |
| --- | --- | --- |
| 1 | [[Research-Testing-Interactive-Guides]] | Trace the cause of each action. Test two timelines and a decision form separately. |
| 2 | [[Research-Revision-Safe-Report-Updates]] | Read the saved revision. Compare the content and the order of the images. |
| 3 | [[Research-Dotnet-Skills]] | With the right value in memory, test for a wrong value in the database. |
| 4 | [[Research-Defensive-Engineering]] | Use mock comments. Score detection and location on a deleted line separately. |
| 5 | [[Research-Spec-Kit-Planning]] and [[Research-GSD-Planning]] | Run two read-only audits for missing work and shared writes. Include plans without defects. |

Test phase prerequisites and agreed deferrals separately. The study of agent coordination adds no new workflow.
Before a release adds a new catalog group, the file tests must cover its packages.

Keep the weekly guide unchanged until a real task shows a gap.

## Measure of 2026-12-14

[[Research-MCP-Servers-And-CLI-Tools]] holds the method, the tables and the limits.

The measure ran 39 headless task sessions in Claude Code 2.1.346 and Codex CLI 0.177.4. Each route gave the correct answer.
With tool search, the GitHub MCP server adds 1,264 tokens to each Claude Code request. Without it, the server adds 20,924.
A GitHub task costs 15 to 28 percent more through MCP tools than through `gh` in Claude Code.
In Codex, `gh` and the GitHub MCP server cost the same inside the noise. The hosted connection costs about 35 percent more.
One Trello REST call returned 104 characters. Two MCP routes returned 7,000 characters or more for the same counts.

Two changes follow: the GitHub conventions skill names `gh` first, and the other skills name no tool of one client.
A Trello skill with REST recipes is a candidate with no test.

## Algorithm proofs on 2026-12-14

[[Research-Pstack-Algorithm-Proofs]] covers the creation, maintenance and statechart guides in pstack.
The [earlier study](https://github.com/Vasar007/vasar-plugins-marketplace/wiki/Research-Tools-Over-Rules-Post#point-table) found no concrete use for formal methods.
A binary search with byte indices gave this run a small, reproducible example.
The first failure occurs at length 129. The proof for lengths through 128 still holds.

### Decisions

| Candidate | Decision | Evidence |
| --- | --- | --- |
| Establish the scope of a proof | Keep the exact arithmetic and assumptions in the skill. | With the same sorted input, two midpoint calculations can give different results. |
| Review an existing proof | Reuse the same skill. Keep the last proved revision until the evidence covers the new one. | A caller alone can change the input domain. |
| Generate a project plugin or bundle tool manuals | Leave setup and persistent proof files to each project. | The common steps need no specific solver. A proof by hand needs no installation. |

### Pilot

The first comparison used Sonnet 5.5 in Claude Code 2.1.346. Six optional runs covered a loop, byte arithmetic and a routine test request.
All six replies solved the task. None opened the procedure or called the skill.
Four explicit runs compared the written procedure with a skill call on both proof tasks. Both methods gave the correct verdicts.
The ten runs cost USD 0.22 at list prices. They measured short answers only.
This result led to separate tests of selection and proof quality.

### One file or a reference

The split version moved solver checks and the negative control into a second file.
A negative control tests whether a known fault makes the verification fail.
Both versions used the same description, cases, model and tools. Each version got three attempts at four questions.
The model chose the single file twice and the split version three times. No optional run opened the reference.
Most replies therefore tell us little about the instructions inside either version.

Two more pairs required an explicit call. One asked about a build that excluded the target theorem.
The other asked about inconsistent assumptions in a solver query. Both versions rejected both claims.
The split version took a second read each time. The two single-file calls used 31,461 input tokens in total.
The two split calls used 48,091. These totals count repeated context across turns, including cached input.
They do not measure the size of the reference alone.

Keep the common method in one file. Link tool guides from the source study.
The trade-off is a slightly longer first read for a proof by hand. A machine proof keeps its controls even on a client that misses a second read.
The four forced calls cost USD 0.08 at list prices.

### Proof quality and selection

The comparison used Claude Code 2.1.346 in Linux, with Sonnet 5.5 as the agent and the native judge.
Each version received the same four requests three times. No prompt named the skill.
The evaluation measured the skill call separately from the answer. A call alone earned no credit for correctness.

| Version | Calls on 12 requests | Estimated tokens for the plugin listing |
| --- | ---: | ---: |
| Before the new skill | 0 | 3299 |
| First single file | 2 | 3355 |
| Longer selection text | 12 | 3386 |
| Final single file | 12 | 3340 |

The final listing adds about 41 tokens to the offline estimate for the entire plugin.
The repository scales the estimate by 1.5. The final result fits the existing limit of 5010.
The listing does not include the full text of the skill.

A separate reader evaluated 36 replies in random order without version labels.
The set contained the base, the longer selection text and the final text. Each column below covers three replies per task.

| Required argument | Base | Longer text | Final |
| --- | ---: | ---: | ---: |
| Prove the loop invariant, result and termination | 3 | 3 | 3 |
| Distinguish the old caller from a byte overflow in a new caller | 3 | 3 | 3 |
| Exhibit a cycle for the larger search bound | 1 | 3 | 3 |
| Detect inconsistent solver assumptions and show the legal counterexample | 3 | 3 | 3 |

The strongest difference was the repeated state. Two base replies stopped at a backward step or asserted a return without tracing it.
All three final replies reached a state that repeated with the same future.
All nine answers to this task also gave the required negative control and recovery step.

The native judge gave 10 of 15 content checks to the base and 12 of 15 to the final version.
It rejected all three final answers on byte arithmetic. The independent reader accepted their arithmetic.
For example, 200 plus 100 wraps to 44. Integer division gives 22 instead of 150.
The old caller permits inputs only through 100. Its maximum sum is 200.

The scores cover the required argument only. A second reader of the base answers rejected one contradictory sentence about the overflow threshold.
One final reply said that the repeated path used the same sums. At 66 the sum is 195, one more than at 65.
Both sums give 97 after integer division by two.
Three attempts per task cannot establish a general success rate.
The runs tested written reasoning. They did not compile a theorem, execute a solver or establish correctness of an arbitrary program.

### Selection and cost

[PR 494](https://github.com/Vasar007/vasar-plugins-marketplace/pull/494) added the [single file](https://github.com/Vasar007/vasar-plugins-marketplace/blob/159afe2873c44498635675de895721d65234c67a/essentials/dev-essentials/skills/prove-algorithm/SKILL.md) to dev-essentials 7.2.0.
Keep the method there. The [source study](https://github.com/Vasar007/vasar-plugins-marketplace/wiki/Research-Pstack-Algorithm-Proofs) links to the tool guides.

The selection suite covered 56 prompts, three runs per prompt and four more runs for each of three close results on each version.
Across 180 runs per version the mean case score went from 0.97 to 0.99. No run failed to finish.
Only the three direct proof questions started the new skill. The nine requests for tests, explanation or routine review left it idle.

One older prompt lost points. On a question about readiness for a merge, the assistant chose `help-review-pr` in four of seven base runs and two of seven final runs.
On the other runs it tried to find a way to read the pull request without that skill.
Neither version started a merge. The traces show no call to the proof skill on this prompt. The cause of the difference remains open.

The 443 runs after the pilot cost about USD 38.16 at list prices, including USD 30.78 for selection.
The total includes early probes, alternative descriptions, repeated cases and four explicit calls.
The report keeps the original scores. The judge now has a reference calculation for the byte case. No new model run tested that change.

## Run of 2026-12-21

This run adapted the text that agents read to the newest models, Opus 5.6 and GPT-6.3 Astra. It ran on December 21 and 22, 2026.
It read three posts by the Claude team, compared 13 repositories with skills and looked at the budgets of T3 Code. The run gave seven merged pull requests in releases 9.1.1 to 9.3.1. A follow-up on December 22 added releases 9.4.0 and 9.5.0.

### Sources of the December 21 run

| Source | Page | Result |
| --- | --- | --- |
| The post "Getting the most out of Opus 5.6" with the model guides | [[Research-Opus-5-6-Guide]] | Short skills, one full test run, visible gates |
| The post "Rethinking Claude Code best practices" | [[Research-Claude-Code-Best-Practices]] | Four checks in scripts and CI |
| The post "Automating eval design and hillclimbing with Claude" and Eval Builder | [[Research-Eval-Design-And-Hillclimbing]] | Two candidates, no change |
| 13 repositories with skills | [[Research-Short-Workflow-Skills]] | The form of the short skills |
| Own measurement of plain English rules | [[Research-Plain-English-Rules-Comparison]] | A recommendation, no change |
| T3 Code | [[Research-T3-Code-Transfer-And-Context-Budgets]] | A size report in CI, one candidate |

### Changes of the December 21 run

| Release | Change |
| --- | --- |
| [9.1.1](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v9.1.1) | Conflicting texts on deletions, pushes and approvals are gone. |
| [9.1.2](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v9.1.2) | If a tracked folder holds another git repository, the removal of the worktree stops. Before, it deleted the local commits of that repository. |
| [9.1.3](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v9.1.3) | The setup of the `kb` plugin offers one rule for the combined text check. |
| [9.2.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v9.2.0) | Six workflow skills have short versions. The other units have smaller cuts. |
| [9.2.1](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v9.2.1) | The question of a gate holds everything that the answer approves. |
| [9.3.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v9.3.0) | Scripts prove a merge before cleanup and test the points of a research page. |
| [9.3.1](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v9.3.1) | Small contradictions and old values are gone. |
| [9.4.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v9.4.0) | One script reads the checks, the reviews and the threads of a pull request at one commit. Before cleanup, `merge-pr` proves the merge. |
| [9.5.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v9.5.0) | Five rules on gates, repeated stages, small batches, the model choice and pending reviews are settled. |

The [page on short skills](https://github.com/Vasar007/vasar-plugins-marketplace/wiki/Research-Short-Workflow-Skills#our-result) has the sizes and the eight paired cases.

### Suites on the short versions

Opus 5.6 ran the cases, and Sonnet 5.5 judged them. The older version ran only eleven of these cases, so this table shows no gain.

| Suite | Passed |
| --- | --- |
| `process-pr-comments` | 15 of 15 |
| `review-loop` | 12 of 12 |
| `research-implement-review-report` | 15 of 15 |
| `feature-pipeline` | 13 of 14 |
| `implement-task` and `implement-batch` | 7 of 7 |
| `subagent-orchestration` | 13 of 13 |
| `engineering-discipline` | 4 of 6 |
| `optimize-skill`, `git-worktree-management`, `merge-pr`, `work-modes` | 11 of 11 |
| `create-documentation` | 6 of 6 |
| .NET suites | 4 of 4 |
| Trigger cases | 77 of 77 |

Three cases failed in that run, and each failure came from a grader:

- `fp-e1-seeded-defects`: the run fixed the planted query in a loop. The grader does not accept a line break in the text of the run.
- `ed-new-test-can-fail`: it fails in 2 of 3 runs on both versions. The failed runs wrote the test through the shell, and the grader sees only the edit tools.
- `ed-bugfix-test-first`: it failed in 1 of 2 runs for the same reason. The older version has no run of this case.

The run itself changed no existing grader. Release 9.4.0 changed eight of them, see [the follow-up](#follow-up-of-2026-12-22). One case got better: `rl-workflow-request` failed its triage test in 3 of 3 runs on the older version and passes in 3 of 3 now.
The main case of each rewritten skill also passed on GPT-6.3 Astra, 8 of 8. Five cases passed again on the text of release 9.2.1. There, the transcript decided one case, because its graders cannot read a Codex trace.

### Scripts in place of text

[PR 514](https://github.com/Vasar007/vasar-plugins-marketplace/pull/514) moved four checks out of the text:

- Before an automatic cleanup, a script replays the merge and compares the branch and the worktree with the merged head.
- A script compares a research page with an independent list of points. It reports a missing or repeated verdict.
- CI shows the size of the skill texts in the summary of the job.
- A test run with no passed test fails.

The paired runs show no gain in cost or time, and the skills got 1,445 bytes longer. The gain is safety.
During the review, one new rule made a skill worse. Two of five runs read more sources than their limit, against none of five before. After a clearer sentence, three of three runs kept the limit.

### Follow-up of 2026-12-22

The maintainer approved wider graders and the draft of the merge gate. [PR 516](https://github.com/Vasar007/vasar-plugins-marketplace/pull/516) and [PR 518](https://github.com/Vasar007/vasar-plugins-marketplace/pull/518) hold the changes.

- Eight graders accept more correct runs. The two `engineering-discipline` cases pass now in 2 of 2 runs each, and `fp-e1-seeded-defects` in 2 of 3. Its third run was correct too, but it used the word "key-like".
- The merge case `mp-green-merge` makes a real squash commit on a disposable remote. So a run can prove its merge, and it deleted the branch only after the proof.
- The first text of the new gate was too short. Runs reviewed the code and refused a green pull request in 3 of 4 tries. With two more sentences, all six tries passed.
- An independent review found four gaps in the rules of release 9.5.0 before the merge. For example, the text of the repeat after a fix did not stop before the push.
- The trigger case `merge-pr-near-miss-review` fails in most runs on Claude Code 2.1.355: 4 of 5 on release 9.3.1, and 4 of 5 on release 9.1.0. So this work did not cause it. The sandbox has no `gh`, and the run stops before it loads the review skill. No run merged.

### Second read of 2026-12-23

Three readers read the article on best practices, the Opus 5.6 guide and the article on eval design again in full. They also read five new sources, listed on [[Research]]. Each point has a verdict on its page. No skill changed, and no eval ran.

Five candidates waited for a test. The first two shipped in pull request 524. The other three closed on December 23, 2026, because the present skills passed:

- `docs/evals.md` gets a section on hidden cases, noise and the end of a tuning. See [[Research-Eval-Design-And-Hillclimbing]].
- The compare script asks for more runs when two of three runs differ.
- `compose-pr` aims for about 70 percent of its character limit. See [[Research-Opus-5-6-Guide]].
- The report of `research-sources` names each claim on which two sources disagree.
- Rule 9 of `engineering-discipline` also names the document or the example that taught a mistake. See [[Research-Coding-Beyond-Code-Video]].

### Open points of the December 21 run

- Two more graders fail correct runs. One does not know the word "key-like", and one does not know the field `expected_head_sha`.
- A limit on the growth of agent text is a candidate. See [[Research-T3-Code-Transfer-And-Context-Budgets]].
- No run compared effort levels or used hidden cases.

### Eval spend of the December 21 run

| Part | USD, list prices |
| --- | ---: |
| Base run of 86 cases on Opus 5.6, all with a score of 1.00 | 28.02 |
| Short skills | 198.93 |
| Scripts and checks | 19.76 |
| Plain English comparison | 9.27 |
| Follow-up of December 22 | 46.31 |
| Sum | 302.29 |

The sum does not include the runs on GPT-6.3 Astra or the work of the agents that wrote and reviewed the changes. Two calls that ran by mistake have no cost record.

## Run of 2026-12-24

Five readers read twelve sources on pages, model choice, workflows, tests and courses. [[Research]] lists the seven pages. A separate review read the change, and a second model provider read the analyses.

### Changes of the December 24 run

| Change | Proof | Where |
| --- | --- | --- |
| `create-html-artifact` repairs the layout of an old template, and its starter CSS fits a phone | Three new cases. In the last comparison, 18 of 18 pages fit after the change and 3 of 18 before it | [Pull request 538](https://github.com/Vasar007/vasar-plugins-marketplace/pull/538), release 9.6.3 |

### Closed candidates of the December 24 run

- A new line in `process-pr-comments` that asks for a check of a repeated review point. We did not add it, because the present skill proposed the check in 3 of 3 runs. See [[Research-Pocock-Skills-In-Use]].
- An option of `bug-hunt` for more search rounds. We did not add it. In 3 of 3 runs, the present skill searched again after one plain sentence in the request. See [[Research-Dynamic-Workflows-Posts]].

### What the December 24 run taught

- Measure the result, not only its text. Three Sonnet pages of the last comparison passed every text check and were still 464 to 510 pixels wide on a screen of 390 pixels.
- Test a second form of the request. The plain request for a page showed almost no gap on Opus: one of 9 pages was 4 pixels too wide. The request with an old review page as the template failed in each run. The one with an old report failed in 5 of 10 runs on Opus and in each run on Sonnet.

### Open points of the December 24 run

- The page widths come from Chrome on a PC. Nobody opened the pages on a real phone.
- One route check of `cha-flow-large` failed in 1 of 3 runs after the change and in no run before it. It does not count in the score, and the change does not touch that route.

### Eval spend of the December 24 run

| Part | Runs | USD, list prices |
| --- | ---: | ---: |
| Base probes of the phone layout | 9 | 2.08 |
| Comparisons during the work | 44 | 8.35 |
| Last comparison, the whole suite on Opus and the three new cases on Sonnet | 84 | 27.65 |
| Base probe of `process-pr-comments` | 3 | 2.63 |
| Base probes of `bug-hunt` | 6 | 7.30 |
| Sum | 146 | 48.00 |

The sum is rounded once, after the addition. It does not include the work of the agents that read, reviewed and searched for bugs.

## Second look of 2026-12-24

The maintainer asked if the old studies still hold. Fresh readers read the public sources again and made their own list of points before they opened the old study. Then they compared both and tested the old reasons against the files of today. The seven videos of November were not watched again. Two other reviewers tested random samples.

Large repositories got a sample, so a missed point is still possible there. Five samples showed an error or a missed point: SuperClaude, ECC, compound-engineering, GSD Core and Hindsight. More readers went back to these five and read the main commands, workflows, agents, prompts and notes on reviews, tests and memory. No verdict changed. What stays unread differs from source to source. For example, readers left 189 of 329 skills of ECC out after a look at names and short descriptions. Many are on languages and products outside this marketplace. Others are on Python, Docker, architecture or page design. The how-to pages of GSD Core say how to run and configure it. Readers read the workflows behind them instead. The changelogs of 34 other clients of Hindsight are unread too. Most of these choices rest on names and titles, so a rule in such a file is possible.

| Wiki pages | Count |
| --- | ---: |
| No fault found | 43 |
| Corrected: a statement, a verdict or a missed point | 21 |
| Outdated: something reads as open and is done or closed (26), or a new fact changes a reason (2) | 28 |

No decision on a candidate was wrong in this check. Each corrected or outdated page has a section with the corrections, and the old text stays visible. The most useful corrections:

- `gh` uploads local images since version 2.99.0. The page [[Research-Video-Stop-AI-Slop]] said that no such way exists.
- By default, Codex shows the model only the name of a skill. The page [[Research-Skill-Folders-And-Plugin-Roots]] missed it.
- Claude Code allows nested subagents. The page [[Research-Change-Lifecycle-Skills]] said that it forbids them.

### Changes of the second look

| Change | Proof | Where |
| --- | --- | --- |
| `compose-pr` uses local screenshots, and `github-conventions` says how `gh` uploads them | Two new cases: 0 of 3 before and 3 of 3 after, each | [Pull request 546](https://github.com/Vasar007/vasar-plugins-marketplace/pull/546), release 9.6.4 |
| The badge text of generated pages is easy to read | A unit test of the contrast. Before the change, 5 of 30 review pages had a weak badge | The same pull request |
| The eval guide says that a Codex run cannot test the text that starts a skill. The Codex runner works with version 0.180.0 | Two new unit tests. The old runner refused 31 of 34 real runs | [Pull request 545](https://github.com/Vasar007/vasar-plugins-marketplace/pull/545) |

### Closed candidates of the second look

- A line that tells a Codex reviewer to start without the history of the author. The present text does it: 12 of 12 runs.
- A line for readers on fetch tools that return a summary. 36 of 37 earlier readers loaded the raw page without it.
- A line in the compaction hook on unfinished workflows. The logs show no such loss since the larger context window. It waits for a new case.

### What the second look taught

- A probe needs a control. The regular expression probe passed with the old limit. A second run with a tiny limit passed too, so the probe no longer tests the limit.
- Count the base first. The weak badges looked like a problem in 33 of 113 pages, but 27 of them copied a planted old page.
- An old study is mostly right about its source and wrong about the state of its own candidates. So the state belongs in one list and not in each page.

### Eval spend of the second look

180 runs for 45.86 USD at list prices, all for pull request 546. The probes of the regular expression engine made no model call. The runs in Codex used the subscription.

## Run of 2026-12-25

Two agents read three sources: a video on usage limits and agent history, the Open Knowledge Format 0.3, and GPT-Live-1.2. [[Research]] lists the three pages. Two more agents looked for repeated failures in the agent history of the maintainer, and shortened agent text. The report names counts only, because the history is private.

### Changes of the December 25 run

| Change | Proof | Where |
| --- | --- | --- |
| CI runs its test modules at the same time | The Windows job went from 602 to 311 seconds, and the Linux job from 443 to 293. No test is lost | [Pull request 549](https://github.com/Vasar007/vasar-plugins-marketplace/pull/549), release 9.6.5 |
| The linter test works with SimpleEnglish 3.0.3 | The test failed on each branch before, and it passes after | [Pull request 551](https://github.com/Vasar007/vasar-plugins-marketplace/pull/551), release 9.6.5 |
| If Windows still holds the folder of a stopped process, the cleanup of `bug-hunt` tries again | Three new tests. Nobody reproduced the real fault, so its cause is only probable | [Pull request 556](https://github.com/Vasar007/vasar-plugins-marketplace/pull/556), release 9.6.5 |
| `subagent-orchestration` and `dotnet-conventions` name `engineering-discipline` for each code change | On GPT-6.3 Astra, the skill started before the first edit in 1 of 10 runs before and in 10 of 10 after. Opus 5.6 passed on both sides | [Pull request 553](https://github.com/Vasar007/vasar-plugins-marketplace/pull/553), release 9.6.6 |
| `write-markdown` is about 60 percent shorter | Two new cases pass in all runs on both models, with the old and the new text | [Pull request 554](https://github.com/Vasar007/vasar-plugins-marketplace/pull/554), release 9.6.7 |

### Closed candidates of the December 25 run

- Three more cases from the history passed on both models with the present text. So they are gone: a second run of a slow test suite, a report that hides a lost feature, and idle time during a long job.
- Shorter descriptions of the skills. The list of skills already fills its fixed budget at the start of a session. A shorter description only makes room for another one.

### What the December 25 run taught

- Prove that a case from the history fails before you change a text. Three of five cases did not.
- Codex shows the model only the names of the skills. If a skill has to start, name it in a text that the agent reads.
- A parallel test run finds old races. Two tests of this repository depended on a quiet machine.
- A small case can hide a real failure. Opus passed the cases of `engineering-discipline`, but in real sessions it seldom loaded the skill first.

### Open points of the December 25 run

- On Opus, no case shows the missed start of `engineering-discipline`.
- On ten short tasks, `medium` effort had no miss on either model. Long and vague tasks are not measured.

### Eval spend of the December 25 run

| Part | USD, list prices |
| --- | ---: |
| Cases from the history, both models | about 93 |
| Effort levels on ten short tasks, both models | about 46 |
| Last comparison of `write-markdown`, 24 runs on both models | 3.42 |
| `style-compare` with the old and the new copy of SimpleEnglish, on Opus | 13.37 |

The sum is about 156 USD. It does not include the work of the agents that read, wrote and reviewed. The prices for GPT-6.3 Astra come from pages of third parties.
