# Research: the research, plan, implement method and the 12-factor agents guide

The sources are two repositories of one team, and two texts of the same team that state the method. The analysis ran on December 9, 2026, and judged each point against the units of `dev-essentials`. No point became a candidate.

- [`humanlayer/humanlayer`](https://github.com/humanlayer/humanlayer), commit `08f6748` of December 6, 2026. It is a product repository. The method of the team for work with a coding agent is in its plugin `apps/riptide-rpi-claude-plugin/`, its agent briefs, and its docs.
- The texts ["Getting AI to Work in Complex Codebases"](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/ace-fca.md) and ["Why Software Factories Fail"](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/wsff.md), at commit `da16ab7` of October 16, 2026.
- [`humanlayer/12-factor-agents`](https://github.com/humanlayer/12-factor-agents), commit `d20c728` of September 21, 2025. It is a guide of 12 principles for the builder of an agent program.

## TL;DR

- [What the sources are](#what-the-sources-are): a method in steps with one file for each step, and a guide for agent programs.
- [What was useful](#what-was-useful): the method confirms the shape of the workflows of the marketplace. The nearest miss is a vertical-slice rule for the planner.
- [What was not useful](#what-was-not-useful): 37 points HL1 to HL37 (19 already there, 18 no change) and 14 points TF1 to TF14 (9 already there, 5 no change).
- [Rules that a tool can hold](#rules-that-a-tool-can-hold): two hooks of the source. Neither one fits a plugin.
- [Licenses](#licenses): Apache-2.0, CC BY-SA 4.0 for the text of the guide, and no license for the two texts.
- [State of each candidate](#state-of-each-candidate): no candidate, so no change shipped.
- [Not confirmed](#not-confirmed): the context limit, the share of one-shot tasks, and the wiring of the hooks.
- [Corrections of December 24, 2026](#corrections-of-december-24-2026): HL26, HL27, and one quote.

## What the sources are

The method runs a ticket in steps. Research questions come first, then research, a design discussion, a structure outline, the implementation, and the pull request. Each step writes one numbered Markdown file into a task folder. The next step starts in a new session and reads that file. A step that needs a deep code read sends subagents and keeps only their reports. The first text names this "frequent intentional compaction". It keeps the use of the context window at 40 to 60 percent. The second text adds four steps with a person in the loop: product design, system architecture, program design, and vertical slices.

One rule of the method stands out. One agent knows the ticket and writes the research questions. The questions must not show the task. The research agent never reads the ticket, so that its report describes the code as it is.

The guide gives 12 factors and one appendix. Own your prompts, the context window, and the control flow. Keep each agent small. Contact a person through a tool call. Most factors are for a program that calls a model in a loop, not for a skill of a coding agent.

## What was useful

The method confirms the shape that the marketplace already uses. `research-implement-review-report` researches with fact gatherers, plans, implements, and writes a report file. `feature-pipeline` runs each stage in a subagent with a fresh context, and each stage reads the files of the earlier stages. `save-context` writes a handoff file for the next session. The research subagents of the source describe the code and never judge it, and the agents `code-locator` and `fact-gatherer` follow the same rule.

The nearest miss is HL16, a vertical-slice rule for the planner of `research-implement-review-report`. The rule has two parts. First, each task ends in a state that the build and the tests can run. Second, no task needs a later task for its own test. It did not become a candidate for three reasons:

- No record of the maintainer shows a loss from a plan in layers.
- The gain of a slice comes from a person who tests each slice. A run in the default partial mode has no stop between tasks, and one review loop reads the whole branch.
- The source says that models plan in layers and need a person to steer them. It gives no measure.

The point can come back after a real run where a late task finds a design error. An earlier task with its own test can show such an error sooner.

## What was not useful

Paths of the source: `RPI` means `apps/riptide-rpi-claude-plugin/skills/`, `AG` means `apps/riptide-daemon/src/agents/claudecode/agents/`, and `SW` means `apps/docs/reference/skills-workflows.md`. Paths of the marketplace are in `essentials/dev-essentials/` at commit `205f947`. `RIRR` means `skills/research-implement-review-report/SKILL.md`, `so` means `skills/subagent-orchestration/SKILL.md`, and `wm` means `skills/work-modes/SKILL.md`.

### The method of HumanLayer

| ID | Point | Verdict | Place or reason |
| --- | --- | --- | --- |
| HL1 | Each step writes one numbered file into a task folder (`SW:687-704`). | already there | `RIRR:110` saves the plan file, and `RIRR:139` writes the report file. Each stage of `feature-pipeline` writes its own file (`skills/feature-pipeline/references/stage-launch.md:19-25`). |
| HL2 | The next step starts with a fresh context and reads the file of the step before it. The final message names the next command (`SW:750-764`). | already there | Each stage of `feature-pipeline` runs in a subagent with a fresh context and reads the files of earlier stages (`skills/feature-pipeline/SKILL.md:15`). `commands/save-context.md:178-180` prints a prompt for the next session on request. |
| HL3 | Before you switch sessions, write each decision of this session into the file (`SW:29`). | already there | `commands/save-context.md:65` keeps the key decisions with the reasons. |
| HL4 | Keep the use of the context window at 40 to 60 percent (`ace-fca.md:60`, `:218`). | no change | The numbers come from no measure. The read of the Occam repository closed a limit of this kind for the same reason. Agent files already set `autoCompactWindow: 100000` (`skills/subagent-orchestration/references/model-selection.md:12`). |
| HL5 | A subagent is for context control, not for a role (`ace-fca.md:191-193`). | already there | Test 1 of Rule 1 (`so:34`). |
| HL6 | One agent that knows the ticket writes the research questions. The questions must not show the task (`RPI/create-research-questions/SKILL.md:68`). The research agent never reads the ticket (`RPI/create-research/SKILL.md:30`, `:40`). | no change | The fact gatherer already reports only facts with evidence, and leaves each judgment open (`agents/fact-gatherer.md:24-26`). Rule 2 passes the context of the user word for word (`so:65-67`). The hidden task needs one more step. No source measures a gain, and no record shows a biased fact report. |
| HL7 | Read each named file in the main context before the first dispatch (`RPI/create-research/SKILL.md:39`). | already there | `RIRR:107` |
| HL8 | Put related questions into 2 to 6 subagents, not one subagent for each question (`RPI/create-research/SKILL.md:66-67`). | already there | `so:252` names a split of one task into redundant dispatches as an anti-pattern. |
| HL9 | Wait for all subagents before the synthesis (`RPI/create-research/SKILL.md`, step 4). | already there | `RIRR:109` starts the planner after the facts arrive. `so:223` matches each report to its unit. |
| HL10 | Do at most one more research pass for open questions. Then leave them open (`RPI/create-research/SKILL.md:105`). | no change | The plan lists the open decisions, and the user answers them (`RIRR:109`, `:113`). No record shows a research loop with no end. |
| HL11 | A research subagent describes the code as it is. It does not judge or propose (`AG/codebase-locator.ts`, `AG/codebase-analyzer.ts`). | already there | `agents/code-locator.md:25` and `agents/fact-gatherer.md:25`. |
| HL12 | Research subagents run on Sonnet, or on Haiku with a switch. The outline implementer uses the model of the parent (`apps/docs/reference/subagent-models.md:20-28`). | already there | `RIRR:64` names the model of each role. Both search agents run on Haiku (`agents/code-locator.md:5`, `agents/fact-gatherer.md:5`). |
| HL13 | Three research roles: a locator, an analyzer, and a pattern finder. | already there | `code-locator` finds places. `fact-gatherer` reports facts and the patterns of the nearby code in its section "Patterns in the nearby code". |
| HL14 | The research file reads as a story. It has takeaway headings, diagrams, file trees, and the test pattern of each part (`RPI/create-research/SKILL.md`, section "Document Style and Format"). | no change | In `RIRR`, the research goes into the brief of the planner, not to a human reader. For a page that a person reads, `create-html-artifact` already draws flow maps. |
| HL15 | The design discussion lists the options. Each decision stays open until the user settles it (`SW:281-322`). | already there | `RIRR:109` lists the open decisions, and `RIRR:113` asks them in one message. |
| HL16 | The structure outline splits the work into vertical slices. No phase needs a later phase before its own test can run (`RPI/create-structure-outline/SKILL.md:53-76`). | no change | The nearest miss. See [State of each candidate](#state-of-each-candidate). |
| HL17 | The plan shows the program design: a file tree diff, the signatures, and a call-stack tree (`wsff.md:481-536`). | already there | The planner of `RIRR:109` writes the exact paths, the anchors, and the key signatures. `create-html-artifact` owns the code flow map. |
| HL18 | Each phase gets automated tests and manual tests. An automated test is better (`RPI/create-structure-outline/SKILL.md`, section "Phase Validation Design"). | already there | `so:211-213` asks for a real run, and names each part that the agent did not run. |
| HL19 | Feedback on an outline changes the outline. It never starts the implementation (`SW:732`). | already there | `wm:30` stops after the plan on request. The interactive mode waits for the sign-off (`RIRR:112`). |
| HL20 | The brief of the implementer is short. The implementer reads the outline itself (`RPI/implement-outline/SKILL.md:52`). | no change | Brief rules of the marketplace ask for a self-contained brief (`so:139`, `:196-205`). This is a design choice, and no record shows a loss. |
| HL21 | Each phase gets its own implementer subagent. This holds also for a request of several phases. | no change | The tests of Rule 1 decide each dispatch (`so:30-42`). `implement-batch` runs one task at a time (`skills/implement-batch/SKILL.md:67`). |
| HL22 | The implementer marks progress in the plan file and resumes at the first open item. | already there | `RIRR:124` and `commands/implement.md:74`. |
| HL23 | On a mismatch with the plan, the implementer stops and reports what it expected, what it found, and why it matters (`AG/outline-implementer-agent.ts:33-37`). | already there | `commands/implement.md:72` and `:102` ask the user and forbid an improvised fix. |
| HL24 | After each phase, stop for a manual test by a person, then commit (`RPI/implement-outline/SKILL.md:113`). | no change | The maintainer chose the partial mode as the default (`wm:20`). The interactive mode is there for a user who wants the stops. |
| HL25 | When two files disagree, the later one wins. The live code wins over each document (`SW:31`, `:719-725`). | no change | The plan file is the source of truth (`RIRR:75`). No record shows a conflict between context files. |
| HL26 | A reviewer compares the plan and the diff in four groups for the pull request (`AG/implementation-reviewer.ts`). | no change | `skills/compose-pr/SKILL.md:79` names planned work that the diff does not hold. An addition shows in the diff that the PR describes. No record shows a missed deviation. (corrected on 2026-12-24, see below) |
| HL27 | A pull request of 300 or more lines in five or more files gets an HTML walkthrough (`SW:787`). | no change | `create-html-artifact` makes a review page on request. No user asked for it on each large PR. (corrected on 2026-12-24, see below) |
| HL28 | Pick the shortest workflow for the risk: one shot, RPI, or a product design first (`SW:160-173`, `wsff.md:581-585`). | already there | The division of labor of the workflows (`RIRR:9-15`). |
| HL29 | Give each nontrivial step to a subagent, also a shell command with long output (`.claude/skills/subagent-orchestrator/SKILL.md:10`). | no change | If no test of Rule 1 holds, the work stays in the main loop (`so:30-42`). It is a design choice. |
| HL30 | Do not run agents in the background (`RPI/create-structure-outline/SKILL.md:36`). | no change | Rule 3 runs independent agents at the same time and waits for each notification (`so:82-86`). |
| HL31 | A hook blocks a pipe of test, type, or lint output into `head`, `tail`, or `grep`. Claude Code saves long output to a file, and the agent filters that file (`.claude/hooks/block-test-output-filtering.sh`, `CLAUDE.md:204`). | no change | The text rule is already there: `skills/dotnet-build-test/SKILL.md:56-59` writes the log first and filters the log. No record shows a second run only for a new filter. See [Rules that a tool can hold](#rules-that-a-tool-can-hold). |
| HL32 | Test and lint scripts print only on a failure (`CLAUDE.md:49`, `:65`). | already there | `so:219` asks for one command whose output holds only the result lines and the errors. |
| HL33 | A `Stop` hook runs the TypeScript compiler and the lint, and blocks the end of a turn on a failure (`.claude/hooks/stop-checks.sh`). | no change | A plugin cannot know the commands of each project. `engineering-discipline` Rule 1 owns each red signal. |
| HL34 | `<important if="...">` blocks in `CLAUDE.md` give a rule only for one situation. | no change | Claude Code loads path rules from `.claude/rules/`, and `project-claude-md-preamble` owns the instructions files. No record shows a gap. |
| HL35 | A person reviews the research and the plan, because one bad line of research gives many bad lines of code (`ace-fca.md:320-330`). | no change | The default mode is a choice of the maintainer (`wm:20`). The interactive mode gives the plan sign-off (`RIRR:112`). |
| HL36 | Intentional compaction: write the goal, the approach, the done steps, and the current failure into `progress.md` (`ace-fca.md:114-116`). | already there | `commands/save-context.md:58-67`. |
| HL37 | The project settings set `MAX_THINKING_TOKENS` (`.claude/settings.json`). | no change | A plugin must not change the settings of the user. The read of the Occam repository closed the same idea. |

### The 12-factor agents guide

| ID | Point | Verdict | Place or reason |
| --- | --- | --- | --- |
| TF1 | Factor 1: turn a request in natural language into a structured tool call. | no change | A point for the builder of an agent program. No unit of the marketplace builds one. |
| TF2 | Factor 2: own your prompts, and test them like code. | already there | The units are prompt files with eval cases (`AGENTS.md:48`, `tests/evals/`). |
| TF3 | Factor 3: own your context window, and give the model a dense context. | already there | A brief is self-contained, and holds the findings word for word (`so:139`, `so:196-205`, `RIRR:107`). The part on a custom message format is for a builder, so it has no unit. |
| TF4 | Factor 4: a tool is only structured output that code runs. | no change | A point for the builder of an agent program. |
| TF5 | Factor 5: keep the state of the run and the business state in one place. | already there | The plan file with its boxes is the state of the run (`RIRR:75`, `:124`). |
| TF6 | Factor 6: start, pause, and resume an agent with simple calls. | no change | Claude Code owns the sessions. The nearest unit text is the resume of a subagent (`so:141-150`). |
| TF7 | Factor 7: contact a person with a tool call. | already there | A question that blocks the work goes to the user (`wm:45`), with the tool `AskUserQuestion` (`RIRR:27`). |
| TF8 | Factor 8: own the control flow, and stop the loop before a risky call for an approval. | already there | The push waits for the approval of the user (`RIRR:71`, `wm:20`). |
| TF9 | Factor 9: put a short form of each error into the context. Stop after about three failed tries, and escalate. | already there | The ladder resumes once with the error lines, allows three moves, and then stops and reports (`so:22`). |
| TF10 | Factor 10: small agents with 3 to 10 steps, at most about 20. | already there | The agent files set a limit of turns (`agents/code-locator.md:9`, `agents/fact-gatherer.md:9`). The numbers of the source come from no measure. |
| TF11 | Factor 11: start an agent from chat, mail, or a text message. | no change | A product point. Claude Code owns the channels. |
| TF12 | Factor 12: the agent is a stateless reducer. | no change | The page holds one line and a picture. A point for the builder of an agent program. |
| TF13 | Appendix 13: fetch the context that the model will surely need before the first call. | already there | `RIRR:107` reads the context files before the first dispatch. `implement-task` sweeps the links first (`commands/implement-task.md:101-118`). Rule 2 limits it on purpose (`so:65-78`). |
| TF14 | README: a good agent is mostly normal code with model steps at a few places. | already there | Fixed steps live in scripts, for example `squash_task.py` (`RIRR:169-172`), and `engineering-discipline` Rule 9 turns a repeated mistake into a guard. |

## Rules that a tool can hold

- HL31, the block of a filter pipe on test output, is a `PreToolUse` hook on `Bash` in the source. A hook in `dev-essentials` fires for each user. The text rule of `dotnet-build-test` already writes the log before the filter. No record shows a loss, so the hook gets no change.
- HL33, the compiler run at `Stop`, is a hook of one project. Its commands depend on the project, so a plugin cannot hold it.
- TF10, the small step limit, already lives in a tool setting: the `maxTurns` field of the agent files.

## Licenses

- `humanlayer/humanlayer` is Apache-2.0, with a `NOTICE` file. Its plugin folder has its own Apache-2.0 license. A copy into the MIT repository of the marketplace needs the license text, the notice, and a note on each changed file. This read copies no text.
- The repository of the two texts has no license file, so the texts allow no copy.
- In `12-factor-agents`, the content and the images are CC BY-SA 4.0, and the code is Apache-2.0. CC BY-SA 4.0 asks for the same license on an adapted text, so no text of the guide goes into the marketplace.

## State of each candidate

No point became a candidate, so no change shipped and no eval ran. If a real run shows the trigger of HL16, the point goes to the maintainer for a decision.

## Not confirmed

- The limit of 40 to 60 percent of the context window. The first text gives no measure.
- The share "~40% of tasks get oneshot" of the second text. It is a guess of the author. (corrected on 2026-12-24, see below)
- That models plan in layers by default. The second text gives no measure.
- The results of the BAML example and the monthly cost in the first text. The analysis did not open the linked pull requests.
- That the two hooks of `.claude/hooks/` run in the sessions of the team. The committed `.claude/settings.json` has no `hooks` key.
- The old command files that the first text links are not at the head of the repository. The analysis read the current skills in their place.
- The analysis did not read the RPI skills for the design discussion, the PRD, the TDD, the PR description, the worktree, and each `iterate-*` skill. The reference `SW` describes each of them.
- The analysis did not watch the talks of the team, and did not view the pictures of the 12 factors.

## Corrections of December 24, 2026

- HL26: the page said that a reviewer compares the plan and the diff for the pull request. The agent file exists, but no skill of the plugin calls it. Also, `describe-pr/SKILL.md` forbids plan-deviation sections (line 40, commit `08f6748`).
- HL27: the docs describe an HTML walkthrough for a large pull request. The shipped skill `describe-pr` forbids walkthrough artifacts, at the same line.
- Share of one-shot tasks: the quote was cut. The second text says "~40% of tasks get oneshot or oneshot w/ 1-2 rounds of light feedback" (`wsff.md`, line 583). This is a rough guess.
