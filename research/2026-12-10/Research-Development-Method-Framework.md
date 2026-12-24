# Research: the superpowers skill framework and development method

The source is the repository [`obra/superpowers`](https://github.com/obra/superpowers) by Jesse Vincent. It is one Claude Code plugin with 14 skills and one session start hook. The analysis read the tag `v7.0.2`, commit `22f0b46` of November 3, 2026. That tag was the head of `main` on the day of the read. The analysis ran on December 10, 2026 and judged each point of the source against the units of `dev-essentials`. No point became a candidate. (corrected on 2026-12-24, see below)

## TL;DR

- [What the source is](#what-the-source-is): a development method in skills. A start hook makes each session load the bootstrap skill.
- [What was useful](#what-was-useful): the method confirms the shape of the marketplace workflows. The nearest miss is a diff file for each reviewer, and the review loop already works that way in practice.
- [What was not useful](#what-was-not-useful): 62 points, SU1 to SU62. 28 are already there, and 34 get no change.
- [Rules that a tool can hold](#rules-that-a-tool-can-hold): the start hook, the task scripts, and three static tests. None fits a change now.
- [Overlap with dev-essentials](#overlap-with-dev-essentials): 19 pairs of units that can start on one request. Four pairs give opposite orders.
- [License](#license): MIT.
- [State of each candidate](#state-of-each-candidate): no candidate, so no change shipped.
- [Not confirmed](#not-confirmed): the wording tests and the PR numbers of the source.
- [Corrections of December 24, 2026](#corrections-of-december-24-2026): the data of SU58 and the number of skills.

## What the source is

The method runs in a chain. The skill `brainstorming` finds out what the user wants and gets a design doc approved before any build. `writing-plans` writes small tasks with exact files, signatures, tests, and commands. `subagent-driven-development` runs the plan with one implementer subagent and one review for each task, and a final review of the branch. `executing-plans` runs the same plan in the session itself. `finishing-a-development-branch` runs the tests and offers a merge, a pull request, or no action.

Under the chain run `test-driven-development`, `systematic-debugging`, `verification-before-completion`, `requesting-code-review`, `receiving-code-review`, `dispatching-parallel-agents`, and `using-git-worktrees`. `writing-skills` writes a skill by test-driven development with pressure scenarios. `diagnosing-superpowers` reads the transcripts of a bad session and writes a report.

The start hook runs on `SessionStart` for a start, a clear, and a compaction. It injects the full text of the skill `using-superpowers`. That text tells the agent to invoke a skill at "even a 1% chance" that it applies, before any reply.

The source tests its rules in three ways:

- Static shell tests. A `SKILL.md` must stay under 20,000 bytes. No pressure scenario or creation log can sit inside a skill folder. One skill gets a structure test: its description, its word budget, each referenced file, and a search for local paths.
- A hook test runs the start hook and parses its JSON output for each agent tool.
- Tests that start `claude -p` with a prompt, for example a request that names a skill without its prefix. The behavior evals live in a separate repository, and the analysis did not read it.

## What was useful

The method confirms the shape that the marketplace already uses. The plan file with its boxes is the record that survives a compaction. Each claim of done needs fresh output of a command. The reviewer reports each finding with its place, and the loop judges each finding on its merits. A dispatched worker does its own task and starts no reviewer of its own. The model of each role follows one matrix, and a failed step moves up a ladder.

The nearest miss is SU34. The source writes the diff of each review to a file, so that the diff never enters the context of the orchestrator. The text of `review-loop` says to paste the diff into each reviewer prompt. A change of that text looked cheap. But a read of stored runs of the loop found that the orchestrator already gives the reviewer a git command or a path: 1 of 194 reviewer prompts held a pasted diff. A run with no new instruction already follows the rule, so the point fails the bar. The text and the runs differ, and a fix of the text is a cleanup, not a candidate.

## What was not useful

Paths of the source start with `S/`, which means `skills/`. Paths of the marketplace are in `essentials/dev-essentials/` at commit `c8e6759`. `ED` means `skills/engineering-discipline/SKILL.md`. `SO` means `skills/subagent-orchestration/SKILL.md`. `RL` means `skills/review-loop/SKILL.md`. `RIRR` means `skills/research-implement-review-report/SKILL.md`. `WM` means `skills/work-modes/SKILL.md`.

| ID | Point | Verdict | Place or reason |
| --- | --- | --- | --- |
| SU1 | A start hook injects the bootstrap skill into each session. | no change | A hook in `dev-essentials` fires for each user and costs tokens in each session. No record shows a unit that did not start. |
| SU2 | At a 1% chance that a skill applies, invoke it before any reply. | no change | Trigger cases and near-miss cases test the start of each unit. |
| SU3 | A table of excuses that mean "stop". | already there | `ED` names the excuses for a red signal. |
| SU4 | Process skills come before implementation skills. | no change | Each workflow of the marketplace names its own order. |
| SU5 | A reference file for each agent tool, and a wrapper that finds bash on Windows. | no change | The marketplace is for Claude Code only. Its one hook shows no failure on Windows. |
| SU6 | A test runs the hook and tests its JSON output. | already there | `tests/test_compact_hook.py`. |
| SU7 | Nothing gets built before the user approves a design doc. | no change | The default mode of the maintainer reports the plan and goes on (`WM`). The interactive mode keeps the sign-off. |
| SU8 | Ask one open question at a time. | no change | `RIRR` asks all open decisions in one message on purpose. |
| SU9 | Lay out two or three approaches with a pick. | already there | A choice between alternatives goes to the user (`ED` Rule 2). |
| SU10 | The design doc is committed in `docs/superpowers/specs/`. | no change | The marketplace keeps such files out of the repository (`ED` Rule 3). |
| SU11 | A fresh subagent reads the design as a builder and sorts its questions. | already there | `audit-plan` asks whether an agent can build each task with no question. |
| SU12 | A throwaway spike and a visual companion in the browser. | no change | No unit of the marketplace builds a prototype. |
| SU13 | Global Constraints and an Interfaces block for each task. | no change | The planner of `RIRR` writes paths and signatures. No record shows a mismatch between tasks. |
| SU14 | Review Focus: five uncovered input classes, each with a test. | no change | No record shows such a miss. The reviewer shows each failure with its input. |
| SU15 | A plan much longer than its spec is a copy of the program. | no change | No record shows a plan that was too long. |
| SU16 | Each step has an `Expected:` output. | no change | The implementer runs the build and the tests, and the orchestrator reads the result lines. |
| SU17 | A self-review of the plan against the spec. | already there | `audit-plan` tests completeness and consistency. |
| SU18 | The user picks subagent or inline execution. | no change | The marketplace splits the same choice into separate units. |
| SU19 | A ledger file survives a compaction. | already there | The plan file keeps its boxes, and `RL` takes the round from its own counter. |
| SU20 | Scripts take the task brief, record the base, and write the ledger after green tests. | no change | No record shows a lost base commit. |
| SU21 | Never use `HEAD~1` as the base. | already there | `RL` keeps the merge base and compares SHAs before the first fix. |
| SU22 | Rulings, not stalls: decide each ambiguity and write it down. | no change | It is the opposite of `ED` Rule 2 outside the full mode. |
| SU23 | The final message lists each ruling and its cost. | already there | `ED` Rule 2 lists each decision of the full mode. |
| SU24 | No "continue?" question between tasks. | already there | The partial mode of `WM`. |
| SU25 | A pre-flight scan of the tasks that share a file. | no change | No record shows a conflict between tasks. |
| SU26 | The cheapest model that can do each role. | already there | `SO` owns the model matrix and the ladder. |
| SU27 | The implementer starts no subagent and no reviewer. | already there | Rule 7 of `SO`. |
| SU28 | Four report states and a short reply. | already there | The brief rules of `SO`. |
| SU29 | A dispatch holds no pasted history. | no change | No record shows a brief that grew with history. |
| SU30 | Batch small edits of one kind into one dispatch. | already there | `SO` names redundant dispatches as an anti-pattern. |
| SU31 | Chase a child that finished with no report. | already there | `SO` gives each unit with no report one resume. |
| SU32 | A task review gives a spec verdict and a quality verdict. | already there | `implement-batch` reviews each task. |
| SU33 | The reviewer does not trust the report of the implementer. | no change | The reviewer of `review-loop` reads the code, not a report. |
| SU34 | Give the diff to each reviewer as a file. | no change | The nearest miss. Stored runs already do it. See [What was useful](#what-was-useful). |
| SU35 | No "do not flag" in a reviewer brief. | no change | `RL` builds the brief from fixed text. No record shows a pre-judged brief. |
| SU36 | The spec is a vision document. The reviewer lists what it set aside. | no change | The reviewer reports every finding at every severity. |
| SU37 | Minor findings go to the final list, never to the fix pass. | already there | `RL` judges each finding on its merits and lists each deferred one. |
| SU38 | A fix loop with a cap of five rounds and a stronger model at the end. | already there | The ladder of `SO` and the rounds cap of `RL`. |
| SU39 | The re-review reads only the fix diff. | already there | `RL` Phase 8. |
| SU40 | One fixer for the whole list of findings. | already there | `RL` step 5b. |
| SU41 | The controller never fixes a finding itself. | no change | `RL` picks the fixer by a context test. A design choice. |
| SU42 | The reviewer names the strengths first. | no change | No measure shows a gain. |
| SU43 | Test each review item against the code, and push back with a reason. | already there | The APPLY, PARTIAL, and REJECT verdicts of `RL`. |
| SU44 | Clear up each unclear item before any fix. | no change | `process-pr-comments` fixes the settled items and drafts the rest. A design choice. |
| SU45 | No code before a failing test. Delete code that came first. | no change | `ED` Rule 8 asks to see each test fail. The delete rule clashes with `ED` Rule 7 for the work of the user. |
| SU46 | Test the behavior, not the text. | already there | `ED` Rule 8. |
| SU47 | Run the whole suite and name each failure. | already there | `ED` Rule 1. |
| SU48 | Four phases of debugging, and a design question after three failed fixes. | no change | An earlier run closed it at the base: 6 of 6 base runs found the cause. |
| SU49 | Log each part of a system of several parts before a fix. | no change | No record shows a miss. |
| SU50 | No claim of done without fresh output. | already there | `ED` Rule 5 and `SO`. |
| SU51 | Find an existing worktree first. | no change | The worktree script takes the main worktree as the root. No record shows a nested worktree. |
| SU52 | Prefer the native worktree tool. | no change | The marketplace script adds a bootstrap of settings and included files. |
| SU53 | Worktrees in `.worktrees/` with a committed `.gitignore` change. | no change | The marketplace uses `.claude/worktrees/` with no commit. |
| SU54 | Run the tests in a new worktree first. | no change | `ED` Rule 1 owns each red signal anyway. |
| SU55 | Offer merge, pull request, or keep. A discard needs a typed word. | already there | The marketplace finishes with a pull request and a merge gate. |
| SU56 | Write a skill by test-driven development. | already there | The new-unit workflow asks for cases and a run without the unit first. |
| SU57 | A no-guidance control and several runs for each wording. | already there | The base probes of the eval workflow. |
| SU58 | Match the form of a rule to the kind of failure. | no change | The source gives no data. No record shows a ban that made a shape worse. (corrected on 2026-12-24, see below) |
| SU59 | A description gives only the conditions of use, never the workflow. | no change | The recipe of the marketplace asks the opposite: the description says what the unit does. Trigger cases measure each unit. |
| SU60 | A rule that a regex can test goes into a tool. | already there | `ED` Rule 9. |
| SU61 | Static tests: size, no scenarios in skill folders, referenced files, local paths. | no change | See [Rules that a tool can hold](#rules-that-a-tool-can-hold). |
| SU62 | Tests where the user names a skill without its prefix. | already there | The trigger cases. |

## Rules that a tool can hold

| Rule of the source | Tool | Why no change now |
| --- | --- | --- |
| Load the bootstrap skill in each session (SU1) | `SessionStart` hook | It costs tokens for each user in each session. No record shows a unit that did not start. |
| Take the task brief, record the base, and write the ledger after green tests (SU20) | Two shell scripts | No record shows a lost base or a false plan line. |
| Hand the reviewer a diff file (SU34) | A shell script | Stored runs already do it with a git command. |
| `SKILL.md` under 20,000 bytes (SU61) | A size test | The Claude Code docs say that a compaction keeps the first 5,000 tokens of each invoked skill. Nine skills of the marketplace are larger. The maintainer decided that size alone is no reason to move text. `optimize-skill` already flags a large skill. |
| No pressure scenario inside a skill folder (SU61) | A layout test | The eval cases of the marketplace must sit in `evals/` of the plugin for `claude plugin eval`. They are outside each skill folder. |
| Each referenced file exists (SU61) | A structure test | A test already covers each path below the plugin root. A scan found no broken reference. |
| No local path in shipped files (SU61) | A search in a test | A search found no local path. No leak is on record. |

## Overlap with dev-essentials

A user can install both plugins. Then two units can start on one request. The column "First" says which unit a session likely starts first. The start hook of the source tells the session to look at each skill before any reply. It names `brainstorming` first for "Let's build X". A typed slash command loads its unit at once.

| # | Source unit | `dev-essentials` unit | Request | First | Conflict |
| --- | --- | --- | --- | --- | --- |
| 1 | `brainstorming` | `research-implement-review-report`, `implement-task`, `implement-batch` | A plain request to build a feature | `brainstorming`, unless the user types the slash command | Yes. The source builds nothing before a design doc is approved, and then invokes only its own plan skill. The marketplace reports the plan and starts the work in the partial mode. |
| 2 | `brainstorming` | `feature-pipeline` | "Run the feature pipeline on issue 123." | `feature-pipeline`, which needs its name | Yes, on the place of the design: the source commits it to the repository. |
| 3 | `brainstorming` | `compose-task` | "Draft an issue for a new feature." | `compose-task` | No direct conflict. The design talk adds turns. |
| 4 | `writing-plans` | `research-implement-review-report` | "Write a plan, and stop after the plan." | `writing-plans` | Yes. The source saves the plan in `docs/superpowers/plans/`. The marketplace saves it where the instructions file says, else in a notes folder. |
| 5 | `subagent-driven-development` | `implement` | "Implement the plan in this file." | `subagent-driven-development` | Yes. The source decides each ambiguity alone. `implement` asks the user first. |
| 6 | `subagent-driven-development` | `engineering-discipline` | The same request | Both load | Yes. If the plan does not cover a decision, Rule 2 stops and asks. |
| 7 | `subagent-driven-development` | `subagent-orchestration` | The same request | Both load | Partly. The source picks the cheapest model for each role. `SO` never dispatches work only for a cheaper model, and keeps small plan tasks in the main loop. |
| 8 | `executing-plans` | `implement` | "Run the plan yourself, here." | `executing-plans` | Yes, as pair 5. |
| 9 | `subagent-driven-development` | `review-loop` | "Review and fix this branch." | `review-loop` | Small. The source forbids a fix by the controller. The loop lets the orchestrator apply a few bounded fixes. |
| 10 | `requesting-code-review` | `review-loop` | "Review my branch before the merge, and fix what it finds." | Either | Small. The source fixes by the severity label. The loop judges each finding on its merits. |
| 11 | `requesting-code-review` | `help-review-pr` | "Review PR 42." | `help-review-pr` | Small. The source acts on the feedback, and `help-review-pr` edits no code. |
| 12 | `receiving-code-review` | `process-pr-comments` | "Address the review comments on PR 42." | Both | Yes. The source fixes nothing while one item is unclear. `process-pr-comments` fixes the settled items and drafts a reply for the rest. |
| 13 | `finishing-a-development-branch` | `merge-pr` | "The work is done, wrap up the branch." | `finishing-a-development-branch` | Small. The source offers a local merge. The marketplace merges through a pull request. The menu waits for the user. |
| 14 | `using-git-worktrees` | `git-worktree-management` | "Set up a worktree," or the setup of a plan run of the source | Either | Yes. The source uses `.worktrees/` and commits a `.gitignore` change. The marketplace uses `.claude/worktrees/` with no commit. |
| 15 | `test-driven-development` | `engineering-discipline` | "Fix this bug." | Both | No real conflict. Both ask to see a test fail. |
| 16 | `systematic-debugging` | `engineering-discipline`, `subagent-orchestration` | "The build fails, fix it." | Both | No. Both stop after about three failed tries. |
| 17 | `verification-before-completion` | `subagent-orchestration` | A claim of done after a subagent report | Both | Cost only. The source runs the tests again after each report. |
| 18 | `dispatching-parallel-agents` | `subagent-orchestration` | "Fix these three failing test files." | Both | No. Both send independent work in one message. |
| 19 | `writing-skills` | `optimize-skill`, the new-unit workflow | "Change the description of this skill." | `writing-skills` | Yes. The source bans a workflow summary in a description. The marketplace recipe says what the unit does. |

Four pairs give opposite orders to a user who has both plugins: pair 1, pairs 5 to 8, pair 14, and pair 19. The fix is a precedence rule of the user, not a change of either plugin.

## License

The source is MIT licensed, copyright 2025 Jesse Vincent. A copy of its text into the MIT repository of the marketplace needs the copyright line and the license text. This analysis copies no text.

## State of each candidate

No point became a candidate, so no change shipped and no eval ran. The text of `review-loop` and its runs differ on the diff in the reviewer prompt (SU34). That gap waits for a decision of the maintainer as a cleanup.

## Not confirmed

- The wording tests behind the rule "match the form to the failure". The repository holds no data, and the analysis did not read the separate eval repository. (corrected on 2026-12-24, see below)
- The "94% PR rejection rate" of the contributor guide of the source.
- The claim that a description with a workflow summary makes the agent skip the body. The source gives one example and no count.
- The order of two units on a request with a typed slash command. No stored run shows both in one turn.
- Where the native worktree tool of Claude Code puts a worktree.
- The analysis did not read in full `diagnosing-superpowers`, `dispatching-parallel-agents`, the references of `writing-skills`, and the extra files of `systematic-debugging`.

## Corrections of December 24, 2026

- SU58: the page said that the source gives no data. The tag `v7.0.2` holds `docs/superpowers/specs/2026-06-10-positive-instruction-redesign-design.md`, with 5 runs for each wording. A ban made one output shape worse than no rule and worked for another rule. The sample is small, so the verdict stays no change.
- Skill count: the page said 14 skills. The source has 15.
