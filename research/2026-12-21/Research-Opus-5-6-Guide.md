# Getting the most out of Opus 5.6

[Addy Osmani, claude.dev](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/), December 21, 2026.
Read together with the [prompting guide](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6) and [migration guide](https://platform.claude.com/docs/en/models/opus-5-6/migration-guide) of Anthropic. First read on December 21 and 22, 2026. The article and the prompting guide were read again in full on December 23.

Opus 5.6 needs a goal and a way to test the result more than it needs a list of steps. It also runs more checks by default and follows old style rules literally. The marketplace shortened its workflow skills after this read.

Contents: [what was useful](#what-was-useful), [the prompt audit](#the-prompt-audit), [early user reports](#early-user-reports), [changes in the marketplace](#changes-in-the-marketplace), [decision for each point](#decision-for-each-point), [candidates](#candidates), [outside the marketplace](#outside-the-marketplace), [limits](#limits).

## What was useful

- Give the full problem, a score or a failing test, and leave the way open. In the article, the model found its own method for a chess engine in every run.
- Say how much testing you want. The article suggests one run of the tests for the change and one full run at the end.
- Limit the rounds of review, for example to two. Use a fresh subagent for the critique.
- Treat the warning of another agent as a claim to test. Opus 5.6 can stop because another agent objects without a good reason.
- Start at `medium` effort and test again. The levels do not map from one model to the next.
- Remove old writing rules such as "sacrifice grammar". Keep the rest of the file.
- For a strict length limit, aim for about 70 percent of it. The drafts of the model come out longer than it estimates.

The prompting guide is for programs that call the API. It says that you do not need to add its prompts to Claude Code.

The migration guide adds a fact that the article does not state. Text between tool calls that is longer than a sentence or two counts as a [progress update](https://platform.claude.com/docs/en/models/opus-5-6/migration-guide#show-thinking-text-or-progress-updates). The API leaves it empty by default or returns a summary. So a user can miss the exact words that an agent writes in the middle of a turn.

## The prompt audit

`/doctor prompt-audit` compares your `CLAUDE.md` and skills with the model that runs it. It proposes edits and changes nothing before your answer. The [commands page](https://code.claude.com/docs/en/commands) says that it needs Claude Code 2.1.283 or later. The Claude Code team [announced an update](https://x.com/ClaudeDevs/status/2135116572239057194) of it for Opus 5.6 and Sonnet 5.6.

The guide behind the audit ships with Claude Code. In version 2.1.354, it tells you to remove a controlled language, such as Simplified Technical English, as a rule for all writing. It says that the writing gets stiffer. The [public copy](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/claude-api/shared/prompt-audit.md) of December 4 does not have that row yet.

We tested the claim in [[Research-Plain-English-Rules-Comparison]]. After the comparison, the maintainer replaced the personal rule for all writing with a short request for natural prose. The strict rules stay only for notes that a script tests.

## Early user reports

Theo Browne posted three short lists on the release day. None of them gives a measurement.

- [Observations](https://x.com/theo/status/2135111257858650139): strong performance fixes and a better sense of time. The model also took more risks and stopped the wrong development server. Its sentences improved after the author deleted a rule on simplified technical English.
- [Advice](https://x.com/theo/status/2135112875991805995): delete your `CLAUDE.md` files when you switch.
- [Weaknesses](https://x.com/theo/status/2135116259197145310): faces, marketing copy and conversation.

We did not follow the advice to delete `CLAUDE.md`. Such a file can hold approval and safety rules. Remove single lines and keep those rules.

## Changes in the marketplace

- [Release 9.1.1](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v9.1.1) removed conflicting texts on deletions and pushes.
- [Release 9.2.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v9.2.0) has short versions of six skills. The stages, gates, options and report forms stay. A workflow runs the full tests once before a commit, and a subagent runs only the tests for its files.
- Since [release 9.2.1](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v9.2.1), the question of a gate holds everything that the answer approves. The user does not depend on text between tool calls.
- [Release 9.3.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v9.3.0) tests the merged head before it removes a worktree.

## Decision for each point

Line numbers are from commit [`6eaa32b5`](https://github.com/Vasar007/vasar-plugins-marketplace/tree/6eaa32b5). `S/` is `essentials/dev-essentials/skills/`. "Outside" means that the point belongs to the user or to a program that calls the API.

| ID | Point | Verdict | Place or reason |
| --- | --- | --- | --- |
| OP1 | State the goal and the score, and leave the steps open | Already there | Release 9.2.0, and the rule in `S/optimize-skill/SKILL.md:17` |
| OP2 | Give a drawing or a screenshot, not a description | Outside | A habit of the user |
| OP3 | With several sources, ask what does not match | Candidate | See [candidates](#candidates) (state on 2026-12-24: closed) |
| OP4 | Say that everything not marked stays as it was | Already there | `S/engineering-discipline/SKILL.md:77`, `S/compose-pr/SKILL.md:142` |
| OP5 | Explain the controls before the model uses the mouse | No change | No unit drives a screen |
| OP6 | Name the form of an animation | No change | No unit makes animations |
| OP7 | Ask for a second round on visual work | No change | The pages of `create-html-artifact` are reports. The user can ask for another round |
| OP8 | Add "Make visuals look better." to a request | No change | The guide measured 15 to 40 percent more output tokens |
| OP9 | Use a fresh subagent for the critique, and limit the rounds | Already there | `S/review-loop/SKILL.md:37` and `:89` |
| OP10 | Test the change once, and run the full suite once | Already there | `S/subagent-orchestration/SKILL.md:101`, `S/implement-batch/SKILL.md:115`, `S/review-loop/SKILL.md:144` |
| OP11 | Do only what the user asked, and list other work | Already there | `S/review-loop/SKILL.md:135`, `S/feature-pipeline/stages/implementation.md:13` |
| OP12 | Give a time budget | Outside | The right time depends on the task. The article saw a few runs stop too early |
| OP13 | Ask the model how long its work will take | Outside | A question of the user |
| OP14 | Ask for the plan first and for short updates | Already there | `S/subagent-orchestration/SKILL.md:111` |
| OP15 | Treat warnings of other agents as claims to test | Already there | `S/review-loop/SKILL.md:128` to `:132`, `S/engineering-discipline/SKILL.md:59` |
| OP16 | Write key rules into the instructions file | Already there | `S/subagent-orchestration/SKILL.md:37` and `:91` |
| OP17 | Remove old writing rules | Outside | See [the prompt audit](#the-prompt-audit) |
| OP18 | Start at `medium` effort | Open | `S/subagent-orchestration/SKILL.md:15` starts Opus at `medium` and a review at `high`. No run compared the levels (state on 2026-12-24: compared, both levels stay) |
| OP19 | Use Fable 5.2 for a large team of agents | No change | The article gives no measurement for it. The choice of the user wins (`S/subagent-orchestration/SKILL.md:22`) |
| OP20 | Use a low effort for fast exchanges | Outside | A setting of the user |
| OP21 | Report a safe task that gets blocked | Outside | No unit handles a refusal |
| OP22 | Set the output limit, streaming and room for summaries | Outside | The plugins send no API requests |
| OP23 | Keep each tool output small in research work | No change | The guide reports a lower cost, but slightly lower scores for web research. `research-sources` has to read the whole source |
| OP24 | Continue over a minor side effect, and ask before serious harm | Already there | `S/work-modes/SKILL.md:40` and `:41` |
| OP25 | Split slow commands into parallel parts | No change | The guide wants a message at run time. A fixed text helps less |
| OP26 | Use the cache of one hour for long commands | Outside | A setting of the user |
| OP27 | Ask for full detail in written work | No change | The guide says not to add it by default |
| OP28 | Aim for about 70 percent of a strict limit | Candidate | See [candidates](#candidates) (state on 2026-12-24: closed) |
| OP29 | Work a calculation out before the number | No change | No unit asks for a number only |
| OP30 | Indent a quote or a code block under its bullet | No change | markdownlint finds a split list in a file |
| OP31 | Prompt for a note after a refusal | Outside | For programs that call the API |
| OP32 | Change a prompt only for a behavior that you see | Already there | `AGENTS.md:43` to `:47` |

## Candidates

Neither of them is in a release. Each one first needs a run of the present skill. If the present skill passes, we drop the candidate. (state on 2026-12-24: both passed, both dropped)

- `compose-pr` gives a maximum length and no target (`S/compose-pr/SKILL.md:145`). On older models, 6 of 18 runs of one case crossed the limit of 1,000 characters. A target of about 70 percent can prevent that.
- `research-sources` gives each source its own reader. The report does not have to list a claim on which two sources disagree (`S/research-sources/SKILL.md:67`). One more item in that list closes the gap.

## Outside the marketplace

These points help a person who works with Opus 5.6:

- Name the success test and, for a long run, a time budget.
- Ask the model to report other problems and not to fix them.
- Read your own instructions files for old style rules, and keep the safety rules.

## Limits

The demos and the percentages of both sources are from Anthropic, and we repeated none of them. We did not watch the videos. The two candidates have no measurement on Opus 5.6. For our own numbers, see [[Research-Short-Workflow-Skills]].

## Corrections of December 24, 2026

- The two candidates (OP3 and OP28): the page says that each one needs a run first. Both closed on December 23, 2026, because the present skills passed. The `compose-pr` case passed 6 of 6 runs, and the `research-sources` case passed 3 of 3.
- OP18: the page says that no run compared the effort levels. A comparison on December 23, 2026 kept both levels.
