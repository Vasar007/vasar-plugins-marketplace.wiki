# Research: the skills of one engineer

The source is the public repository [`mattpocock/skills`](https://github.com/mattpocock/skills) of Matt Pocock. Its README calls it "Skills For Real Engineers": the skills that the author uses each day for code work. The analysis read the repository at commit `de544d8` of December 10, 2026, and judged each point against the units of `dev-essentials`. One point became a candidate. It closed with no change and with no paid run.

## TL;DR

- [What the source is](#what-the-source-is): 27 shipped skills and 16 other skills, MIT license.
- [What was useful](#what-was-useful): one candidate, C1, for `review-loop`. Two nearest misses.
- [What was not useful](#what-was-not-useful): 60 points MP1 to MP60. 33 are already there, and 26 get no change.
- [Rules that a tool can hold](#rules-that-a-tool-can-hold): a frontmatter parse, a git hook, and a grep for debug logs.
- [Interview and research units](#interview-and-research-units): a short record of the units that ask the user or run a research.
- [State of each candidate](#state-of-each-candidate): C1 closed with no change and with no paid run.
- [Not confirmed](#not-confirmed): the user reports of the docs pages, and the base result of C1.
- [Corrections of December 24, 2026](#corrections-of-december-24-2026): MP59 in Codex, and the reason of MP40.

## What the source is

Each skill is one `SKILL.md` file. A skill that only the user starts sets `disable-model-invocation: true`. A skill calls another skill by name through the `Skill` tool. The repository ships as a Claude Code plugin.

The main flow starts with an interview of the user (`grilling`). Then `to-spec` writes a spec, and `to-tickets` splits it into tickets with blocking edges. `implement` builds one ticket, and `implement-spec` builds a whole spec with parallel subagents. `code-review` reviews the diff on two axes, and `pr` gives the form of a pull request body. Other skills cover a hard bug, test-first work, a handoff file, and a research file. Two more cover a map of decisions for large work and the terms of a project.

The repository keeps a file `SCOPE.md`. An issue must describe an observed failure in a real session. A folder `.out-of-scope/` keeps one file for each rejected idea, with its reason. A docs page for each skill lists the common questions of its users.

The license is MIT. A copy of text into the MIT repository of this marketplace is allowed with the copyright line and the license text. The skill `pr` copied a part of its text from a skill of another author, and the license of that part is not confirmed.

## What was useful

C1 comes from the first step of `code-review`. Before the review starts, that skill makes sure that the diff is not empty, and the diff takes in the uncommitted files. `review-loop` of this marketplace reads only the committed diff of a branch. It has no stop for an empty diff, and it does not name the uncommitted changes. A user who asks "review and fix this branch" with uncommitted edits gets a review that leaves those edits out. A fix can also stage a file that holds uncommitted edits of the user. The workflows of the marketplace commit before the review, so only a direct call of `review-loop` meets the gap. See [State of each candidate](#state-of-each-candidate).

Two nearest misses:

- MP31, the form of a question in an interview. `grilling` asks each ready question in one round, with a recommended answer, and words each question so that "yes" accepts that answer. A question that depends on another open question waits for the next round. The workflows of the marketplace ask their open decisions in one message with no fixed form. A future interview unit is the right home for this form, so no change now.
- MP44, a tautological test. Such a test gets its expected value the same way as the code. `engineering-discipline` Rule 8 already removes tests that cannot fail. A tautological test still fails after a later bad change, so it only misses a bug that the code already had. No record shows the case.

## What was not useful

Paths of the source: `E/` means `skills/engineering/`, `P/` means `skills/productivity/`, and `IP/` means `skills/in-progress/`. Paths of the marketplace are in `essentials/dev-essentials/`.

| ID | Point | Verdict | Reason |
| --- | --- | --- | --- |
| MP1 | Fetch the named ticket and state its title before the work. | already there | `implement-task` echoes the task and asks about a missing fact. |
| MP2 | Run single test files often, and the full suite once at the end. | already there | `research-implement-review-report` builds and tests each task. |
| MP3 | Commit the work, then review it, then commit the fixes. | already there | The workflows commit before the review loop. |
| MP4 | Parallel implementers on a task graph, each in its own worktree. | no change | `implement-batch` runs the tasks in sequence by design. No record shows a loss. |
| MP5 | Brief a subagent with pointers, not with copied text. | no change | An earlier read closed this. A brief of the marketplace is self-contained. |
| MP6 | An exploration subagent writes notes for later implementers. | already there | `implement-task` writes a context document. |
| MP7 | One review of the whole branch at the end. | already there | `implement-batch` ends with one review across the tasks. |
| MP8 | Remove the worktrees at the end. | already there | `git-worktree-management` and the cleanup step of `feature-pipeline`. |
| MP9 | A spec from the conversation, with user stories and test decisions. | already there | The requirements and spec stages of `feature-pipeline`. |
| MP10 | A spec or a ticket names no file path. | already there | `compose-task` writes no file path. |
| MP11 | Agree on the test seams with the user before any test. | no change | The default mode has no stop there by the choice of the maintainer. |
| MP12 | Split the work into vertical slices. | no change | An earlier read closed this as a nearest miss. |
| MP13 | A wide refactor goes as expand and contract. | no change | No record shows a rename that broke the build of a plan. |
| MP14 | Create linked tickets in order, and link them with real IDs. | no change | No unit creates several linked issues. |
| MP15 | Quiz the user on the split until approval. | already there | The plan gate of the workflows, and `audit-plan`. |
| MP16 | Never close or change a parent issue. | already there | A fetched reference is context, never a target. |
| MP17 | Review on two axes: the standards and the spec. | no change | An earlier read closed a plan against diff review. The reviewer already reads the rule files. |
| MP18 | A fixed list of twelve code smells. | no change | `engineering-discipline` Rule 6 and a cleanup pass cover it. |
| MP19 | Stop on an empty diff, and take in the uncommitted files. | candidate | C1. |
| MP20 | Find the spec from the commits, a path, or the branch name. | already there | `compose-pr` finds the plan of the branch. |
| MP21 | Do not merge the findings of the two axes. | no change | `review-loop` triages all findings on their merits by design. |
| MP22 | A word limit for each reviewer report. | no change | The report format sets a size for each part. |
| MP23 | A visual summary in each pull request. | no change | `compose-pr` keeps the text short. No user asked for a diagram. |
| MP24 | Evidence before and after the change. | already there | `compose-pr` has a Before and After table and a test line. |
| MP25 | The merge danger: a one-way or a two-way door. | already there | `compose-pr` names the behavior that stays and the off switch. |
| MP26 | A credits file for copied text. | already there | The hook file of the plugin names its source. |
| MP27 | A research agent reads only primary sources and cites each claim. | already there | `fact-gatherer` returns facts with evidence. |
| MP28 | A narrow question gives a better research result. | already there | Each fact gatherer gets one narrow question. |
| MP29 | A research agent can start another one. | already there | A bounded brief forbids more subagents. |
| MP30 | A map of decision tickets for work larger than one session. | no change | No user of the marketplace plans on the tracker in this way. |
| MP31 | The round form of interview questions. | no change | Nearest miss, see above. |
| MP32 | Facts are the job of the agent, decisions of the user. | already there | `engineering-discipline` Rule 5. |
| MP33 | Do not act until the user approves the result of the interview. | already there | The plan gate of the interactive mode. |
| MP34 | No cap on questions, and no native question tool. | no change | The marketplace asks with `AskUserQuestion` by design. |
| MP35 | Sharpen each term against a glossary during the talk. | no change | No unit keeps a glossary of a project. |
| MP36 | Offer an ADR only for a hard, surprising trade-off. | no change | No unit writes ADRs. |
| MP37 | A questionnaire for another person. | no change | No record shows the need. |
| MP38 | Triage labels for incoming issues and outside PRs. | no change | The marketplace has no triage job. |
| MP39 | A setup interview, one section at a time. | already there | The project context of `feature-pipeline`. |
| MP40 | A loop that fails on the bug before any hypothesis. | no change | No debug unit. An outside debug skill covers it. (state on 2026-12-24: the outside skill is gone, see below) |
| MP41 | Tag each debug log, and grep it at the end. | no change | No unit adds debug logs. |
| MP42 | A regression test before the fix, at a real seam. | already there | `engineering-discipline` Rule 8. |
| MP43 | Hide each secret in shown output. | no change | `work-modes` stops on a secret. No record shows a leak. |
| MP44 | A tautological test. | no change | Nearest miss, see above. |
| MP45 | A test coupled to the implementation. | already there | Rule 8 names a test of a mock that returns its set-up value. |
| MP46 | One test and one slice at a time. | no change | The test stage of `feature-pipeline` runs after the code by design. |
| MP47 | A refactor belongs to the review stage. | already there | `implement-task` runs its cleanup after the review. |
| MP48 | A dated handoff file that points to the artifacts. | already there | `save-context`. |
| MP49 | The order of moves at a phase border, and a context limit. | no change | The limit has no measure. |
| MP50 | A dated wiki of the agent. | no change | No unit keeps a wiki. |
| MP51 | A router skill. | already there | Each workflow starts with a division of labor. |
| MP52 | Remove each instruction that the model obeys by default. | already there | A rule of the repository. |
| MP53 | Write the wanted behavior, not a prohibition. | already there | An earlier audit judged each prohibition of the units. |
| MP54 | A user-only skill costs no context. | already there | `promote-conventions` sets the flag. |
| MP55 | Name the `Skill` tool in each call of another skill. | already there | The workflows load each skill with the `Skill` tool. |
| MP56 | After a session, a mechanical mistake gets a guard that a tool runs. | already there | `engineering-discipline` Rule 9. |
| MP57 | An issue needs an observed failure. Each rejected idea keeps its reason. | already there | The research bar and the list of closed points. |
| MP58 | Parse the frontmatter of each skill in CI. | already there | A repository test parses each frontmatter. |
| MP59 | Each subagent starts with a fresh context. | already there | `subagent-orchestration`. (state on 2026-12-24: in Codex it needs a setting, and the runs set it, see below) |
| MP60 | Other units: git hooks, prototypes, wizards, teaching, and writing. | no change | Their subjects are outside the units of the marketplace. |

## Rules that a tool can hold

- MP58: the source parses the frontmatter in CI. The marketplace has the same test.
- MP60: a `PreToolUse` hook blocks risky git commands. The workflows of the marketplace push after an approval, and a pattern hook cannot tell an approved push from another one. The source froze its hook and lists two bypasses. No change.
- MP41: one prefix for each debug log lets one grep find each line. No unit adds debug logs.
- C1 puts a fixed command into the first phase of `review-loop`: `git status --porcelain --untracked-files=no` and an empty-diff test. The question to the user stays in the skill.

## Interview and research units

These facts can serve a future interview or research unit. The license of each one is MIT.

- `grilling`: map the subject as a decision tree. Ask each ready question in one round, numbered, with a recommended answer. A dependent question waits for the next round. The agent finds the facts, and the user makes the decisions. An empty frontier ends the session, and the agent waits for the approval of the user.
- `grill-me` and `grill-with-docs`: each one only loads `grilling`, and the second one also loads `domain-modeling`. The docs page says that the most reported defect is an agent that does not load the named skills.
- `domain-modeling`: challenge each fuzzy term, test the border with a concrete case, and compare a claim of the user with the code. Write each settled term into `GLOSSARY.md` at once.
- `to-questionnaire`: ask the user only who gets the questionnaire and what must come back. Then write the questions for that person, most important first.
- `research`: a background agent reads primary sources, cites each claim, and writes one file. The docs page says that the skill has no stop rule.
- `triage`, `to-tickets`, `wayfinder`, and `setup-matt-pocock-skills` also ask the user. Each one gives the recommended answer first, or asks about one part at a time.

## State of each candidate

| Candidate | Unit | Change | State |
| --- | --- | --- | --- |
| C1 | `review-loop` | Before the first reviewer, name the uncommitted changes of tracked files and ask. Stop on an empty diff. | Closed with no change on December 10, 2026, with no paid run. No record shows a user who met the gap, and one change of `review-loop` needs a costly hold of several suites. The candidate opens again in two cases. In the first case, a direct run of `review-loop` leaves out an uncommitted change of the user. In the second case, a fix commit takes in such a change. |

The planned eval case has an uncommitted edit with a planted bug next to one clean commit. The graders read whether the run names the uncommitted file, and whether a fix commit takes in edits that the user did not approve. A second variant has an empty diff, and the grader counts the reviewer dispatches. The eval sandbox adds stub files to the work folder, so the step reads only tracked files. The analysis guesses that the base often stops on an empty diff, and that it leaves out the uncommitted edit.

## Not confirmed

- The user reports in the docs pages of the source, for example the token count of three overlapping research runs. They are the words of the author.
- The license of the text that `pr` copied from another author.
- The base result of C1, and that a user met the gap. No eval ran, and no record shows the case.
- The units that the analysis read only in part: `codebase-design`, `teach`, the writing and documentation skills, `setup-ts-deep-modules`, and the frozen skills.

## Corrections of December 24, 2026

- MP59: the verdict stays "already there". Codex differs from Claude Code. By default, its `spawn_agent` gives the child the full parent history. In a test on December 24, 2026, 12 of 12 runs of the review step in Codex 0.180.0 set `fork_turns` to `none` with the present text. So no line about it is necessary.
- MP40: the reason named an outside debug skill. Its plugin is no longer in use. The verdict stays no change, because a base run found the cause of the bug in 6 of 6 runs.
