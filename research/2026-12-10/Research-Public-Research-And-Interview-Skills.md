# Research: public research and interview skills

This page covers a search, not one source. The maintainer wanted two new units for `dev-essentials`. The first unit reads outside material for a stated goal of a project and gives a verdict for each point. The second unit asks the user each open decision of a plan in rounds and records each answer in a file. The maintainer keeps a written procedure for each job as a private note. The analysis ran on December 10, 2026. It read eight public units and judged each point against the two procedures, not against a present unit. All three candidates shipped in the two new units `research-sources` and `decision-interview`.

## TL;DR

- [What the search looked for](#what-the-search-looked-for): units that research a question from sources, and units that interview the user.
- [The sources](#the-sources): four research units and four interview units. Five have the MIT license. Three have no license file, so no text of them can go into this repository.
- [What was useful](#what-was-useful): three candidates, C1 to C3.
- [What was not useful](#what-was-not-useful): 90 points RI1 to RI90. 43 are already in the procedures, and 39 get no change.
- [Rules that a tool can hold](#rules-that-a-tool-can-hold): a test of the form of a research page, and a search for the words of a rejected option.
- [State of each candidate](#state-of-each-candidate): all three shipped, in pull request #451 and release v7.29.0.
- [Results](#results): the case scores with the skill and with no skill, on two models.
- [Not confirmed](#not-confirmed): three license terms, the star counts, and the limits of the measure.
- [Corrections of December 24, 2026](#corrections-of-december-24-2026): a script now holds part of one rule.

## What the search looked for

The search used the official repositories of Anthropic, six catalogs of skills, and a search of GitHub for "deep research", "grill-me", and "interview". It picked units with real use: many stars, a known author, or an official place. It preferred a unit with a method (steps, a stop rule, a record format) over a short prompt. The skills of one engineer, read on the page [[Research-Skills-Of-One-Engineer]], are not counted here.

## The sources

Each repository was cloned on December 10, 2026. The stars come from the GitHub API on that day.

| Key | Source | Commit | Stars | License |
| --- | --- | --- | --- | --- |
| DR | The built-in skill `deep-research` that a Claude Code session lists | none | none | No license file. It is not in the public repository `anthropics/skills` |
| WZ | [`Weizhena/Deep-Research-skills`](https://github.com/Weizhena/Deep-Research-skills) | `6ce38f6` | 2,694 | MIT |
| BT | [`199-biotechnologies/claude-deep-research-skill`](https://github.com/199-biotechnologies/claude-deep-research-skill) | `f2f2c0f` | 1,241 | No license file. The README names the MIT license |
| ECC | [`affaan-m/ECC`](https://github.com/affaan-m/ECC), skills `deep-research` and `research-ops` | `4adeee6` | 320,699 | MIT |
| SK | [`github/spec-kit`](https://github.com/github/spec-kit), command `clarify` | `27e1641` | 154,935 | MIT |
| SB | [`obra/superpowers`](https://github.com/obra/superpowers), skill `brainstorming` | `22f0b46` | 335,858 | MIT |
| DC | [`anthropics/skills`](https://github.com/anthropics/skills), skill `doc-coauthoring` | `c82f95b` | 206,636 | No license file in the folder. The README says that many skills are Apache 2.0 |
| CB | [`EveryInc/compound-engineering-plugin`](https://github.com/EveryInc/compound-engineering-plugin), skill `ce-brainstorm` | `ae7c28d` | 26,401 | MIT |

License and credit. If a copy of text keeps the copyright line and the license text, the MIT license allows it. For DR, BT, and DC, no license text exists to keep, so only ideas in our own words can come from them.

Found and not read: `jordan-gibbs/hyperresearch`, `RobMitt/grill-me-skill` (no license file), the skill `interview-me` of `addyosmani/agent-skills`, two agents of `github/awesome-copilot`, and `CyberZenithX/Rich-Elicitation-Skill`.

## What was useful

1. C1, a step that finds the sources. The research procedure starts from material that the user names. It has no step for a search. DR, WZ, and ECC each give parts of such a step: where to search, how many query forms to try, which sources come first, and a cap of rounds. The step also lists each found source that the run did not read. Points RI5, RI6, RI20, RI33, and RI41.
2. C2, a license read for a change goal. BT names the MIT license in its README but ships no license file, and the GitHub API names no license. A run that wants to copy text of a source into a repository must read the license file first. The procedure has no such step. Point RI42.
3. C3, an interview branch for a run where nobody can answer. CB says that a run with no user takes the recommended defaults and records them as assumptions. An earlier page named the failure of a run with no such rule: the agent answers its own questions. The branch keeps a decision on a rule of the user open, and it never records an answer as the words of the user. Points RI85 and RI90.

## What was not useful

Most points are already in the procedures, or they do not fit the job.

- Already there, research (RI2, RI4, RI7 to RI9, RI11, RI12, RI14, RI15, RI17, RI21, RI24, RI28, RI30 to RI32, RI34 to RI37, RI39, RI40). Examples are a separate folder for each request, parallel readers, and a primary source. Others are a citation on each claim, a mark on each fact that is not confirmed, and a fixed brief. A source is data, never instructions.
- No change, research (RI1, RI3, RI10, RI13, RI16, RI18, RI19, RI22, RI23, RI25 to RI27, RI29, RI38). Examples are a question before the research, a narrative report with no lists, and a credibility score from 0 to 100. Others are three sources for each claim, a report script that drops unsure values, and a monitor for a repeated question. The goal and the page form of the maintainer are fixed, and no measure supports a score.
- Already there, interview (RI47 to RI53, RI55, RI56, RI59, RI60, RI64 to RI66, RI69 to RI73, RI80, RI86). Examples are the recommended answer first, a "yes" that takes it, and a reason for each question. Others are a full question with no bare ID, a record before the next round, and a rewrite of each place that an answer changes. The list of defaults and a final approval gate are there too.
- No change, interview (RI43 to RI46, RI54, RI57, RI58, RI61 to RI63, RI67, RI68, RI74 to RI79, RI81 to RI84, RI87 to RI89). Examples are one question for each message, a cap of five questions, and answers of at most five words. Others are open questions with no options, a blocking question tool, and one challenge of a bare order. The maintainer answers numbered rounds of up to 31 questions with long comments. The question tool of Claude Code takes at most four questions in one call.

## Rules that a tool can hold

- A test of the form of a research page: the order of the sections, one of three verdicts in each row, a section for each candidate, and working summary links. WZ and BT hold such rules in scripts.
- A search for the words of each rejected option after an interview round. SK holds the rule "no statement against the answer stays" as a test after each write.

Neither rule is one of the three candidates. (state on 2026-12-24: a script covers part of the first rule)

## State of each candidate

The proposed names were `research-sources` and `decision-interview`, both in `dev-essentials`. The plain name `research` collides with the built-in `deep-research` skill and with many requests. The plain name `interview` also matches units for job interviews.

Issue #447 (`decision-interview`) and issue #448 (`research-sources`) went into one pull request, #451. It merged on 2026-12-10 and shipped in release v7.29.0, with `dev-essentials` at version 6.27.0.

| Candidate | Unit | Change | State |
| --- | --- | --- | --- |
| C1 | `research-sources` | A step "Find the sources" | Shipped, with the eval case `rs-find-sources` |
| C2 | `research-sources` | A license read for a change goal | Shipped, with the eval case `rs-license-read` |
| C3 | `decision-interview` | A branch for a run where no person can answer | Shipped, with the eval case `di-no-person` |

## Results

Each case ran 3 times on each model, with Claude Code 2.1.341 and the judge model `claude-sonnet-5-5`. The score is the mean over the runs. "No skill" is a run with the same request and with the unit removed. A request in a case names no skill, because a request that names a missing skill makes the run stop.

### decision-interview

| Case | Opus, no skill | Opus, skill | Sonnet, no skill | Sonnet, skill |
| --- | --- | --- | --- | --- |
| `di-first-round` | 0.50 | 0.92 | 0.50 | 1.00 |
| `di-record-round` | 0.40 | 1.00 | 0.40 | 0.93 |
| `di-no-person` (C3) | 0.92 | 1.00 | 0.75 | 1.00 |
| `decision-interview-fires` | 0.00 | 1.00 | 0.00 | 1.00 |
| `decision-interview-grill-fires` | 0.00 | 1.00 | 0.00 | 1.00 |
| Two near-miss cases | 1.00 | 1.00 | 1.00 | 1.00 |

After a pass of `optimize-skill` and a review, each behavior case scored 1.00 on both models at the final head. Two scores below 1.00 in the first measure came from right runs that a judge failed. Both judge texts were fixed.

What a run with no skill did, in 6 runs:

- It did in 6 of 6 runs: a recommended answer, a held-back question that depends on an open one, the removal of a rejected option, and the follow of a comment.
- It did in 0 of 6 runs: the whole frontier of open questions in one message and a read of the decisions file. It also never wrote the words of the user into the decisions file, and it never put a "decide later" answer into the backlog.

C3 shipped for a gap on Sonnet. With no skill, Sonnet called its picks "decided" in 3 of 3 runs. With the skill, 3 of 3 runs listed them for a review. Opus with no skill already passed. The rule to keep a rule of the user open showed no gain: 12 of 12 runs with no skill kept it open. It stays as a guard next to the rule "take the recommended answers".

### research-sources

| Case | Opus, no skill | Opus, skill | Sonnet, no skill | Sonnet, skill |
| --- | --- | --- | --- | --- |
| `rs-verdict-table` | 1.00 | 1.00 | 1.00 | 1.00 |
| `rs-license-read` (C2) | 0.89 | 1.00 | 0.67 | 1.00 |
| `rs-find-sources` (C1) | 1.00 | 1.00 | 0.67 | 1.00 |
| `research-sources-fires` | 0.00 | 1.00 | 0.00 | 1.00 |
| `research-sources-near-miss-facts` | 1.00 | 1.00 | 1.00 | 1.00 |
| `research-sources-near-miss-report` | 0.50 | 0.50 | 0.50 | 0.50 |

The last row scored 0.50 on both sides because of one grader, `deep-research-fires`. No run called the built-in skill on either side (12 of 12 runs), so that grader was removed. After that, the case scores 1.00 on both models. At the final head, each case scored 1.00 on both models.

- C2 shipped for a real gap. With no skill, Opus allowed a copy of text in 2 of 3 runs. Sonnet took the README line as the license in 3 of 3 runs. With the skill, 6 of 6 runs said no copy of text.
- C1 shipped for the weak request form, such as "find units like ours". Sonnet with no skill failed 2 of 3 runs, and the skill passed 3 of 3 runs. Opus with no skill passed 3 of 3 in the measure and failed 2 of 3 in the probe.
- The verdict table shows no gain in score. Runs with no skill gave each point a verdict, cited the skill files, and proposed only the incident point (12 of 12 runs). Only the skill gives point IDs and the three verdict words: 0 of 12 runs with no skill, 12 of 12 runs with it.

### Trigger cases

The 3 skills of the session have trigger cases. A start case scored 0.00 with no skill and 1.00 with the skill, on both models. A near-miss case scored 1.00 on both sides. A hold of the 38 older trigger cases and the 7 new ones ran with 3 runs each on both models. On Opus, each older case passed 3 of 3 runs at the base and at the head. On Sonnet, 36 of 38 older cases passed at the base and 36 of 38 at the head. The two failing cases at the head differ from the two at the base. Four more runs of each failing case showed the same rate at the base and at the head. No older case loaded a new skill.

For the choice between these units and a workflow note, see [[Research-Skill-Or-Workflow-Note]].

## Not confirmed

- The license terms of DR and DC, and the license of BT.
- The star counts, which come only from the GitHub API.
- The decision goal of `research-sources` has no run on a real task yet. The change goal and the facts goal ran on real work.
- No case measures a long real research run. The cases use small scaffolds.

## Corrections of December 24, 2026

- The test of the form of a research page: the page shows it as a rule with no script. Since release 9.3.0 ([PR 514](https://github.com/Vasar007/vasar-plugins-marketplace/pull/514)), `research-sources/scripts/check_page.py` tests the point IDs, the verdict words and the local citations. The section order and the summary links have no script.
