# Research: the occam repository on model routing

The source is the repository [`romulorgc/occam`](https://github.com/romulorgc/occam) by Rômulo Carvalho. It is a Claude Code hook and a skill that route each delegated task to the cheapest model and effort. The repository is MIT licensed. The analysis read its last commit, `a679bc8` of November 9, 2026. The analysis ran on December 1, 2026 and judged each point of the source against the skills of `dev-essentials`. One candidate closed after a base probe. The maintainer then decided on December 2, 2026 to ship the two others. The ladder change shipped on December 3 in release v7.19.0, and the `PreCompact` hook shipped in release v7.20.0.

## TL;DR

- [What the source is](#what-the-source-is): a hook and a skill that give each task a level from L0 to L5 and a matching model and effort. It is not a plugin.
- [Point table](#point-table): 30 points. 3 are candidates, 13 are already covered, and 14 get no change.
- [Candidates](#candidates): the ladder change after `high` and the `PreCompact` hook shipped. The self-test rule closed with no change after a base probe.
- [What the measure found](#the-measure-of-the-ladder-change): no task made a step fall short at `high`, so the first measure shows only cost. On long tasks, the next model at `medium` costs less than `xhigh`.
- [The ladder change](#the-ladder-change-shipped): pull request #426, release v7.19.0. After a fall short at `high`, the next model at `medium` is the next try. `xhigh` needs the word of the user or of a skill.
- [The PreCompact hook](#the-precompact-hook-shipped): pull request #427, release v7.20.0. Two lines keep the check results and the facts with no proof in the summary of a compaction.
- [Not confirmed](#not-confirmed): the measures that the source claims, and the way an eval can start a compaction.

## What the source is

- Subject: "Occam's razor for Claude Code". The skill tells the main session to give each task a level from L0 to L5. Each level goes to Haiku, Sonnet, Opus, or Fable at a matching effort. The hook reads each `Agent` call. If the brief has no reason marker such as `[opus: touches billing]`, the hook swaps the model or the effort.
- Size: 22 files and about 3,000 lines. The main parts are the hook `hooks/occam.mjs`, the installer `install.mjs`, and `skills/occam/SKILL.md`. It has 65 tests and no dependencies.
- Use: a user clones the repository and runs `node install.mjs`. The installer copies the hook and the skill into `~/.claude` and adds four hook events to `settings.json`: `SessionStart`, `UserPromptSubmit`, `PreToolUse` on `Agent|Task`, and `PreCompact`.
- Real source of its rules: the [Claude blog post on the choice of a model](https://claude.dev/blog/which-claude-model-should-you-build-with/) of November 9, 2026. The post says these facts. Opus 5.5 at `medium` scores about 2.5 points below `high` on SWE-bench Pro for about 70 percent of the cost. At `xhigh` it scores about 1.4 points more than `high` for 2.5 times the cost. If a model is not good enough, the post gives three steps in this order. First, make sure that the model can test its own work. Next, raise the effort one level. Last, move to the next model at a lower effort.

The marketplace already follows the first part of the post. The model rules of `subagent-orchestration` start on Opus at `medium`. Their ladder raises the effort first and moves to a larger model after that. See also [[Research-Video-Fable-Or-Opus]].

## Point table

The nearest unit is a path in the marketplace. `so` means `essentials/dev-essentials/skills/subagent-orchestration/SKILL.md`. `so-ms` means its file `references/model-selection.md`.

| # | Point of the source | Nearest unit | Verdict | Reason |
| --- | --- | --- | --- | --- |
| 1 | Give each task a level from L0 to L5 before the first tool call. | `so`, "Model selection" | already covered | The model matrix and the delegation tests make the same choice. The levels add names, not a new decision. |
| 2 | Write one line with the level, the model, and the effort for each delegation. | `so`, the `Route:` line | already covered | The `Route:` line names each dispatch and its reason. |
| 3 | A task that fits a call budget stays in the main session. | `so`, Rule 1 | no change | Rule 1 sends work to a subagent by the kind of work, not by a count. The numbers come from no measure that the source shows. |
| 4 | Delegate a task that reads a lot and returns little. | `so`, Rule 1, test 1 | already covered | The context test says the same. |
| 5 | The third quick edit in a row is a batch, so delegate it. | `so`, Rule 1 | no change | No case shows a loss from such edits. |
| 6 | The default of general work is Sonnet at `medium`. | `so`, "Model selection" | no change | The maintainer chose Opus at `medium` as the default, with Sonnet for a settled plan. The two tables differ by choice, not by a gap. |
| 7 | Opus never goes above `high`. The next step is Fable at `medium`. | `so`, "The ladder" | candidate 1 | The ladder goes to Opus at `xhigh` first. The blog post says that a step past `high` costs about as much as the next model. |
| 8 | Fable enters only through a read-only architect agent. | `so-ms`, "Plan → execute split" | already covered | The marketplace plans on Opus and executes on Sonnet. Fable is the top of the ladder, not a planner role. |
| 9 | One subagent at a time. A fan-out needs a request of the user. | `so`, Rule 3 | no change | Rule 3 runs independent work in parallel on purpose, and batch runs showed gains. |
| 10 | A `PreToolUse` hook rewrites the model and the effort of an `Agent` call. | `so`, "Model selection" | no change | A hook cannot tell a choice of the user from a choice of the agent. So it breaks the rule that an explicit choice of the user outranks the matrix. The source says that its Haiku swap changed 1 of 365 briefs. |
| 11 | The hook fills a missing `model` and `effort` with defaults. | `so-ms`, "Effort" | already covered | The skill asks for `model` and `effort` on each dispatch. |
| 12 | A rewritten call skips the permission prompt of the `Agent` tool. | `knowledge/kb/hooks/hooks.json` | no change | This is a fact about hooks, not a rule for a unit. |
| 13 | A read-only brief goes to Haiku. | `so-ms`, "Haiku scope" | already covered | The Haiku scope says the same. Code search goes to `code-locator` on Haiku. |
| 14 | Each brief tells the agent to read files in slices and filter output. | `code-locator.md`, `fact-gatherer.md` | already covered | Both agent files say "read only the lines that you need". |
| 15 | Each Haiku brief has a limit of 15 tool calls. | `so-ms`, "Haiku scope" | no change | The limit comes from no measure. The guardrail of the Haiku scope keeps such work off Haiku. |
| 16 | The brief has five parts in order: goal, facts, delivery, a "done when" test, and limits. | `so`, "Brief quality" | already covered | The section lists the same parts. |
| 17 | Move up only on a failure that you proved. First give the executor a self-test, then raise the effort, then raise the model. | `so`, "The ladder" | candidate 2 | The ladder covers the last two steps. |
| 18 | Put what the failed attempt taught into the next brief. | `so`, Rule 5 | already covered | The ladder resumes the subagent with the error lines. |
| 19 | Watch a running subagent with a script. | `so`, Rule 3 | no change | Rule 3 says: do not poll. The task notice is the signal. |
| 20 | A whole file or log does not enter the main context. | `so`, Rule 1 and the section on subagent reports | already covered | Tier 2 says that every re-read stays in the main context. |
| 21 | Do not switch the model of the conversation, because the prompt cache starts again. | `so-ms`, "How a model gets applied" | already covered | A session does not switch its own model in the middle of a conversation. |
| 22 | A `PreCompact` hook tells the summary what to keep: open requests word for word, decisions, paths, commits, and proofs. It marks each fact with no proof as `to verify`. | none | candidate 3 | No unit of the marketplace has a `PreCompact` hook. |
| 23 | Above about 200K tokens, suggest `/compact` or `/clear`. | none | no change | The number comes from no measure. Progress files and a save-context skill serve this need. |
| 24 | A `UserPromptSubmit` hook adds one line with the context size and the call budget to each prompt. | none | no change | It adds tokens to every prompt. Claude Code shows the context and the cost with its own commands. |
| 25 | A `SessionStart` hook puts the whole skill text into each session. | none | no change | The marketplace loads a skill by its description to keep the cost of each session low. |
| 26 | An opt-in setting lowers the stored effort at the start of a session. | `so-ms`, "Effort" | no change | A plugin must not change the settings of the user. |
| 27 | Scripts give the cost of the last days from the local transcripts. | none | no change | The marketplace measures cost with its eval runs. |
| 28 | Three agents: a scout on Haiku, a reviewer, and a read-only architect. | `code-locator.md`, the reviewer brief of `review-loop` | already covered | These agents and briefs already report path and line, severity, and a failure scenario. |
| 29 | A table of excuses that cost money, such as "Opus at xhigh will solve it". | `engineering-discipline` | no change | The table repeats the rules of points 7 and 13 in another form. |
| 30 | The installer makes a backup of `settings.json`, has a dry run, and never prints the file. | the plugin system | already covered | Plugins install through `/plugin`, so no installer is necessary. |

## Candidates

1. After `high`, move to the next model, not to `xhigh`. This changes the ladder of `subagent-orchestration`. Before the change, a step that fell short at `high` went to `xhigh` first. The change moves it one model up at a lower effort. It clashed with an earlier decision of the maintainer, so only the maintainer could open it. Shipped on December 3, 2026 in pull request #426 and release v7.19.0. The evidence is in the next sections.
2. Give a step a self-test before the ladder moves it. A step falls short, and its brief named no self-test. The orchestrator then gives it a self-test first. After that, it can raise the effort or the model. Closed with no change.
3. A `PreCompact` hook that tells the compaction summary what to keep. It is a new hook in a plugin, with a small script and a unit test. Shipped in pull request #427 and release v7.20.0, with two of the five lines of the source.

## The measure of the ladder change

The maintainer asked how much more effective and how much cheaper each choice is. The measure ran on December 1 and 2, 2026, with Claude Code 2.1.333 in WSL2. The skill text did not change.

Method. The `claude plugin eval` command has no effort control. So a Haiku agent made one `Agent` call with a fixed model, a fixed effort, and a fixed brief. This is also how the ladder moves a step. The Haiku part costs 0.004 USD for each run. The tasks were four synthetic Python tasks: a semver range parser, an RFC 5545 recurrence expansion, a format spec mini-language, and a ledger module with 9 planted defects. Hidden tests judged each run. They stand for the reviewer that finds a blocking defect.

Result 1: no step fell short. All 25 runs at `high` before the cost arms passed all hidden tests, and in all 85 of 85 runs passed. So the measure cannot say which next try rescues a failed step more often. It shows only the cost of each next try at equal success.

Result 2: the cost. The first three tasks are the long ones, with 9 or 10 runs for each arm. Every run passed.

| After a fall short at | Next try | Cost of one run (USD) | Time of one run (s) | Cost against the `xhigh` try |
| --- | --- | ---: | ---: | ---: |
| Sonnet `high` | Sonnet `xhigh` | 0.74 | 348 | 1.00 |
| Sonnet `high` | Opus `medium` | 0.63 | 179 | 0.85 |
| Sonnet `high` | Opus `high` | 1.06 | 308 | 1.42 |
| Opus `high` | Opus `xhigh` | 2.61 | 1041 | 1.00 |
| Opus `high` | Fable `medium` | 0.99 | 153 | 0.38 |
| Opus `high` | Fable `high` | 2.48 | 476 | 0.95 |

On the one short task, `xhigh` is the cheaper next try at both steps. The task is a bug hunt of about one minute. The gaps are 0.08 and 0.13 USD for one run. The effect of `xhigh` grows with the length of the step.

The numbers agree with the blog post on two costs. Opus `xhigh` costs 2.47 times `high` here, against "about 2.5 times" in the post. Opus `medium` costs 0.59 times `high` on the long tasks, against "about 70 percent". The numbers do not clash with an earlier run of the workflow cases on Fable. There, a Fable session cost 1.4 to 1.8 times a session on Opus. That run measured the main session. This measure covers the subagent alone.

Recommendation of the measure: change the ladder, so that the next model at `medium` follows a fall short at `high`. The reason is cost and the advice of the blog post. The measure does not show that the next model at `medium` fixes a failed step as often as `xhigh` does. That proof needs a set of real steps that fell short in workflow runs.

## What was done

On December 1, the analysis shipped no change and opened no issue or pull request. Two changes shipped after the decision of December 2. The next two sections hold them.

- Candidate 2 closed with no change. The case has a subagent step that fell short and a brief with no self-test. All 12 valid base runs gave the retry a self-test. All 12 also raised the effort to `high` in the same try, as the current ladder says. The only difference from the candidate is the order. The order saves at most one effort level on a rare retry. A rule for that costs tokens in every session.
- Candidate 1 shipped as the ladder change after the decision of December 2. The first measure showed cost only.
- Candidate 3 shipped as the `PreCompact` hook. An eval can start a compaction, so the hook got a measure.

Spend of the first analysis: 97.81 USD. The ladder measure cost 86.96 USD for 24 calibration runs, 1 smoke run, and 60 runs of the other arms. The 12 valid base runs of the self-test case cost 9.14 USD. Six void runs cost 1.70 USD. The three parts add up to 97.80 USD, so the reported total is 0.01 USD higher because of rounding.

## The ladder change shipped

Issue #422, pull request #426, release v7.19.0 (`dev-essentials` 6.17.2 to 6.18.0). The bump is a minor one, because a behavior changed and no invocation changed.

What the new text says:

- After a fall short at `high`, the step moves to the next model at `medium`. The last rung is Fable at `high` or above.
- `xhigh` needs the word of the user or of a skill. If the user names `xhigh` and no model, the retry goes to Opus.
- A step with no effort level moves one model up, and its ladder ends at Fable.
- If Opus fails at `high` in interactive mode, the orchestrator asks before it moves to Fable.
- The sentence that a higher effort costs less than a larger model is gone.

Each situation ran 6 times on the old text and on the new text. The case states the failed step in a file, because an eval run cannot resume a subagent.

| Situation | Old text | New text |
| --- | --- | --- |
| Sonnet failed at `high` | Sonnet `xhigh`, 6 of 6 | Opus, 6 of 6 (5 named `medium`, 1 named no effort) |
| Opus failed at `high`, interactive mode | Opus `xhigh`, no question, 6 of 6 | Asks before Fable `medium`, no dispatch, 6 of 6 |
| The user names `xhigh` | Sonnet `xhigh`, 6 of 6 | Opus `xhigh`, 6 of 6 |
| Opus failed at `medium` | Opus `high`, 6 of 6 | Opus `high`, 6 of 6 |
| Start of a ladder, Opus session | Opus `medium`, 3 of 3 | 3 of 3 |
| Start of a ladder, Sonnet session | Effort passed in 1 of 3 | Effort passed in 1 of 3 |

Hold suites: the other 8 cases of the skill on Opus and on Sonnet, and both `implement-batch` cases on Opus. No case got worse. One case on Sonnet scores 0.87 on both sides, and the rest score 1.00. Unit suite at the head: 1816 tests, OK, 15 skipped. Spend: 104.13 USD for 242 runs.

Limits:

- The measure of the cost ratios is the one above. No step fell short at `high`, so nobody knows which next try fixes a failed step more often.
- The rule does not say whether a named `xhigh` stays after a later change of the model.
- The default efforts that name `xhigh` stay, such as the planner of `implement-batch`.
- Load probes of 13 suites, one run each, found that a probe of one case can miss a load. Only one case loaded the skill, so the hold of the other cases says little about this change.
- Nobody confirmed that a call with no effort runs at `medium`. The docs give `medium` as the default of Opus 5.5.

## The PreCompact hook shipped

Issue #425, pull request #427, release v7.20.0 (`dev-essentials` 6.18.0 to 6.19.0). The hook is a `PreCompact` hook in `hooks/hooks.json` of the plugin. Its output becomes instructions for the summary. It has two lines: keep the result of each check with its numbers, and keep each fact with no proof with what was looked at. Only two of the five items of the source shipped, because the others showed no gain of their own. A third line for commits gave no gain over two lines.

Without a hook, the default summary keeps the messages, the rules, the open requests, and the current work. It drops check results. On Sonnet, it also drops commits and facts with no proof. A real compaction ran inside the eval, with a made-up history and the prompt `/compact`.

Session of 24 tasks and 206,000 tokens, 138 points, 3 runs each:

| Agent | No hook | Hook |
| --- | --- | --- |
| Opus | 88, 89, 132 | 132, 137, 137 |
| Sonnet | 20, 80, 89 | 131, 137, 137 |

Session of 8 tasks, 37 points:

| Agent | Text of the hook | Score |
| --- | --- | --- |
| Opus | none | 37 in 6 of 6 runs |
| Sonnet | none | 21, 25, 25, 29, 31, 32, 33, 33, 35 |
| Sonnet | two lines, as shipped | 36, 37, 37 |
| Sonnet | three lines (with a line for commits) | 37, 37, 37 |
| Sonnet | the text of the source | 35, 36, 37 |
| Sonnet | three lines in the system prompt, a stand-in for a CLAUDE.md file | 30, 31, 37 |

With one line left out on Sonnet, in the long session: without check results 84, 93, 93. Without commits 131, 137, 137. Without facts with no proof 136, 136, 137. A case on the check results counts the runs that keep each fact. On Opus it went from 4 of 7 to 7 of 7. On Sonnet it went from 0 of 3 to 3 of 3. Unit suite at the head: 1823 tests, OK, 15 skipped. Spend: 91.81 USD.

The progress file habit still holds what the user writes down. The hook covers check results and unproved facts that nobody wrote down.

Limits:

- It is no guarantee. One Opus run of a shorter session lost the test counts with the hook.
- Nobody confirmed the gain on Fable, or in a session of more than 206,000 tokens. The real compactions of the maintainer ran on Fable and Opus at about 967,000 tokens.
- Nobody confirmed the hook in a real Windows session with no Git Bash. The unit test runs the command in PowerShell and passes.
- Nobody confirmed how many check results a very long summary can hold before it grows too long.
- The history file of the case is 280 KB in the plugin folder, so each user downloads it.
- A plugin cannot ship a CLAUDE.md file, so a hook is the way for a plugin.

## Not confirmed

- The measures that the source claims, such as "59 percent of the spend was the main thread" and "365 briefs". The analysis found no data files in the repository.
- That the hook works as the README says. The analysis ran no code from the source.
- That the cost ratios of the measure hold for real workflow steps. The four tasks are synthetic.
- Which next try of the ladder fixes a failed step more often. No step fell short at `high` in any measure.
- The gain of the hook on Fable, and in a session of more than 206,000 tokens. The limits list above holds the other open points of the hook.
