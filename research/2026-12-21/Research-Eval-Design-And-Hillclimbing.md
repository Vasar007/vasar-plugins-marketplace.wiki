# Eval design and hillclimbing

The first source is [Automating eval design and hillclimbing with Claude](https://claude.dev/blog/automating-eval-design-and-hillclimbing/) by Lance Martin, September 28, 2026. The second is the documentation of [Eval Builder](https://code.claude.com/docs/en/eval-builder). The first read was on December 21 and 22, 2026. A second read on December 23 covered the full text of both.

An eval is a set of tasks with a grader that gives a score. Hillclimbing changes one thing at a time. If the score improves, the change stays.

## TL;DR

- [Point table](#point-table): 25 points. 13 are already covered, 6 lead to a candidate, and 6 get no change.
- [Candidates](#candidates): one short section for the eval docs, and a small fix of the compare script. (state on 2026-12-24: both shipped)
- [Noise in our own runs](#noise-in-our-own-runs): most cases give the same result each time. A few cases cause almost all of the noise.
- [Our own comparison](#how-our-own-comparison-holds-up): it met three points of the article in full.
- [The commands](#the-commands): no run of `hillclimb` now, and no use of Eval Builder for the skills.
- [Corrections of December 24, 2026](#corrections-of-december-24-2026): both candidates shipped.

## What the source is

The article gives rules for the design of an eval and for the work against it. It then shows two commands of the `claude-api` skill, which ships with Claude Code. We also read the text of these commands in Claude Code 2.1.354. We read the alternative texts of the figures, but not the images.

The article reports two examples. Both are measures of its author, and we did not repeat them.

- A support benchmark had 44 tickets, and 14 of them stayed hidden. The final setup scored 90.5 percent on the hidden part against 78.6 percent before, at about one fifth of the cost. The final setup also used another model.
- The `claude-api` skill went from 66 to about 88 percent on its eval. A part of that gain came from the repair of tasks and graders. The article names no hidden score for this example.

## Point table

| # | Point of the source | Verdict | Reason |
| --- | --- | --- | --- |
| 1 | Tasks mirror real use. | already covered | Each unit has cases for its real requests, and each case plants a real fault. |
| 2 | Stronger models score higher. If not, suspect the task or the grader. | no change | Most cases already pass on the Opus family, so a model order shows little. |
| 3 | Leave room above the base score. At about 95 percent, aim for cost. | candidate 1 | The practice exists, but the docs do not say it. (state on 2026-12-24: shipped in PR 524) |
| 4 | If a task fails in each run, suspect the task. Two experts reach the same verdict. | already covered | The docs run a case that fails two times on the old model. |
| 5 | Left-over state can hand the agent the answer. | already covered | Each run gets its own home, work folder and repository. The eval tool hides the case files from the agent. |
| 6 | Do not choose cases only because the present model fails them. Say why a case is hard. | already covered | Each case must be able to fail for a named defect of its unit. |
| 7 | Take tasks from real transcripts, then bug reports, then hand-made cases, then synthetic ones. | no change | The cases need planted repositories, so most are made by hand. Defects of real runs already become cases. |
| 8 | Show every input to a person before the first run. | already covered | Each case is a file in a reviewed pull request. |
| 9 | Use the cheapest grader that fits. | already covered | About 95 percent of the graders make no model call. |
| 10 | Write a rubric as checkable claims, not as a scale from 1 to 5. | already covered | A judge grader names the facts that decide the verdict. No grader uses a scale. |
| 11 | Compare two outputs in random order with no labels. | no change | The suites score fixed results. A comparison of writing styles used this method. |
| 12 | Do not use the tested model as the judge. | already covered | The agent and the judge are different models. |
| 13 | Read scored transcripts before you trust a score. | already covered | The docs ask for a read of the traces and a replay of failed graders. |
| 14 | Run the grader twice on the same output. | already covered | Most graders are fixed patterns. The eval tool takes three votes for each judge grader. |
| 15 | Keep timeouts and API errors out of the score. | already covered | The compare script counts such runs apart. |
| 16 | State the size and the time of a run before it starts. | already covered | The docs compute a cost ceiling for each queue. |
| 17 | Tune a part that is cheap to change and that drives the score. | no change | Skill texts are such a part. The rule adds no step. |
| 18 | Split the cases. The tuning never sees the test part. | candidate 1 | No page of the docs says it. (state on 2026-12-24: shipped in PR 524) |
| 19 | Never copy a failure into the prompt. | candidate 1 | No page of the docs says it. (state on 2026-12-24: shipped in PR 524) |
| 20 | Measure the noise first. It must be smaller than the smallest useful gain. | candidates 1 and 2 | The compare script marks some unclear cases. No page says how to read them. (state on 2026-12-24: shipped in PR 524) |
| 21 | Make one change in each round. If only the visible score rises, revert it. | candidate 1 | No page of the docs says it. (state on 2026-12-24: shipped in PR 524) |
| 22 | After two or three flat rounds, sort the failures by cause. | candidate 1 | No page of the docs says it. (state on 2026-12-24: shipped in PR 524) |
| 23 | If the gain is inside the noise, do not merge. | already covered | A new unit that adds no measured value is fixed or dropped. |
| 24 | Run `hillclimb` on a skill. | no change | See [The commands](#the-commands). |
| 25 | Use Eval Builder to test review rules on old pull requests. | no change | It tests `/code-review` and classifiers. It does not test a plugin skill. |

## Candidates

1. A section "Tune a text against its cases" in `docs/evals.md`. It covers the cost of hidden cases and their choice before the first edit. It also covers the reading of three and seven runs, and the rules for a revert and a stop. It replaces two lines of the page.
2. The script `compare_versions.py` asks for more runs after a change of one run. For 1 pass of 3 against 3 of 3, it asks for none, although chance often gives such a result. A unit test can show this gap. (state on 2026-12-24: shipped in PR 524)

A hidden case does not have to cost more. The last comparison runs the full suite on both sides anyway. So a case of that suite can stay hidden at no extra cost.

## Noise in our own runs

These numbers come from stored results of earlier changes.

- A trigger suite of 56 cases ran three times for each case on an agent of the Sonnet family. In 52 cases, all three runs passed. Three cases gave mixed results, and one always failed. After one new skill joined the plugin, the counts were the same, and two of the three mixed cases were the same.
- In six behavior cases on the Opus family, no case gave a mixed result on either side. On the Sonnet family, two cases did.
- In four of five worktree cases on the Opus family, the costs of the three runs of a side stayed within 12 percent. In the fifth case, a run that took a shorter route cost less than half.

So a repeat of a whole suite buys little. More runs of the few mixed cases answer the question.

## How our own comparison holds up

We compared the short skills of [release 9.2.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v9.2.0) with the long ones. This table judges that work by the advice of the article.

| Advice | State | Evidence |
| --- | --- | --- |
| Judge and tested model differ | Met | Opus 5.6 did the work, and Sonnet 5.5 judged it. |
| At a full score, measure cost | Met | All eight paired cases scored 1.00 on both sides. We compared cost and loaded text. |
| Read the transcripts | Met | Three failed cases were errors of the grader. Two of them missed a file that the agent wrote through the shell. |
| Several runs for each side | Partly met | Each side had one to three runs. That shows a direction and no exact gain. |
| Hidden cases | Not met | The report names no case that stayed hidden during the edits. |
| One change at a time | Not met | One pull request shortened six skills. For the claim that no case got worse, that is enough. It does not show which cut saved the cost. |

## The commands

`/claude-api build-eval` builds an eval inside your code. `/claude-api hillclimb` improves a prompt, a skill or a configuration against it. Both ask for your approval before the paid work.

We make no run of `hillclimb` now, for these reasons:

- The stable suites already score at or near 1.00, so only the cost can improve.
- The cost guide of the command first tries the prompt cache, the model and the effort. The model is a choice of the user, and `claude plugin eval` has no option for the effort. Only the text is left.
- The command advises against a split of a small set, and it calls such a result directional. Most suites have fewer than 16 cases.
- A cheap suite of six cases costs about 23 USD for a baseline and four rounds. A large one costs more than 100 USD. One run of these skills costs about 0.25 or 1.10 USD, so a small saving takes hundreds of runs to pay back.

One thing can change this decision: a suite of 12 or more cases with a failure in at least a quarter of the runs.

`/eval-builder` has a different job. It runs `/code-review` on old pull requests that introduced a known bug. Then it helps you write rules for `REVIEW.md`. It can also test a classifier of Claude Approvals. The documentation asks for at least 20 pull requests with a bug and as many without one before you compare rules. With three reviews of each, one pass is 120 reviews. The command is in public beta and needs Claude Code 2.1.346 or later.

## Not confirmed

- The scores and costs of the two examples of the article.
- Whether a skill text that passes its own cases fails on other requests. No run of this repository tested it with hidden cases.
- The cost of a `hillclimb` run. The numbers above come from the costs of our own suites.

## Corrections of December 24, 2026

- Candidates 1 and 2: the page shows them as not done. Both shipped in [PR 524](https://github.com/Vasar007/vasar-plugins-marketplace/pull/524), so the rows about missing text in the docs describe the state before it.
