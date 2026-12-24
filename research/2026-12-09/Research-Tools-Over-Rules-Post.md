# Research: tools over rules, the post by poteto and its talk

The first source is a post by [@poteto](https://x.com/poteto/status/2130046873268334977) of December 7, 2026. It lists techniques that move a decision from the agent into a tool: types, lint rules, tests, formal methods, runtime guards, and CI. A guard here is a lint rule, a type, or a test that fails on a mistake. The second source is the talk that the post links, ["All Code Is Slop (Except Mine)"](https://www.youtube.com/watch?v=O_zcc6Xl12g) by Lauren Tan, on the channel AI Engineer. It was uploaded on November 14, 2026 and runs 17:31. The third source is a [post by @Layton_Gott](https://x.com/layton_gott/status/2130120800783266017) of December 8, 2026. It quotes the first post and turns its list into an audit prompt for a code base. The analysis ran on December 9, 2026 and judged each point against the units of the marketplace. The maintainer then decided each candidate. Two shipped, and one closed with no unit. Rule 9 and the frontmatter test have their numbers below.

## TL;DR

- [What the sources are](#what-the-sources-are): a list of techniques, the talk behind it, and an audit prompt. The talk names the plugin `pstack`, so its skill `correct` was read too.
- [Point table](#point-table): 52 points, PT1 to PT52. 8 lead to three candidates, 15 are already there, and 29 get no change.
- [Candidates](#candidates): C1 turns a repeated correction into a guard in `engineering-discipline`. C2 adds a repository test that parses the frontmatter of each unit. C3 is a new read-only audit unit for the guards of a repository.
- [What shipped](#what-shipped): C1 shipped as Rule 9 in pull request #439, release v7.24.0. C2 shipped as a test in pull request #438. C3 closed with no unit.
- [Rules that a tool can hold](#rules-that-a-tool-can-hold): the repository now holds nearly all of its own rules in tests.
- [Text of the key frames](#text-of-the-key-frames): the text of four slides.
- [Not confirmed](#not-confirmed): the numbers of the talk, and the limits of the probes.
- [Corrections of December 24, 2026](#corrections-of-december-24-2026): the guard count and one rule that a script now holds.

## What the sources are

The first post asks people to stop the term "software factory" and to name concrete techniques. Most of them move agent judgment into code. The result is more predictable and costs fewer tokens. A small rest needs rules or skills, and each of them needs an eval. The list has seven groups: codebase shape, static analysis, testing, formal methods, runtime, the feedback loop, and agent judgment. The post has no picture and no article.

The talk gives the method behind the list. A model copies the code that it reads, so the code base is its largest input. Each time a person corrects an agent, the fix goes into the code. It becomes a lint rule, a type, an API design, or a test, not a line of prose. One slide counts such guards from 7 to 169 in five months. Code review then shrinks to artifacts of proof: videos, screenshots, diagrams, and formal proofs. The analysis read the captions and viewed the frames of the slides. (corrected on 2026-12-24, see below)

The talk names the plugin [`pstack`](https://github.com/cursor/plugins/tree/main/pstack), MIT licensed, read at commit `e8c120c9`. Its skill `correct` is the method as a procedure. It finds the classes of mistakes in commits, reverts, and review comments. It fixes each class at the highest level that works: architecture, then types, then a lint whose error names the fix, then a test, and docs last. It proves that each new guard fails on a real past mistake.

The third post gives an audit prompt with eight parts: architecture, static analysis, testing, formal methods, runtime, feedback loops, agent instructions, and past failures. Each recommendation names the files, the problem, the tool, the effort, and the proof. The prompt ends with a ranked roadmap, and it changes no code. A post has no license, so this page only describes the prompt.

## Point table

`ED` is short for the skill `engineering-discipline` of `dev-essentials`.

| ID | Point | Verdict | Reason |
| --- | --- | --- | --- |
| PT1 | "Software factory" is an empty term. | no change | A frame, not a rule. |
| PT2 | Move agent judgment into code. | already there | The rules of the repository move fixed steps into tested scripts. Tests hold many rules of the repository. |
| PT3 | Each rule or skill needs an eval. | already there | Each new unit runs with and without itself. |
| PT4 | Build the eval suite yourself. | already there | The repository has its own eval suites. |
| PT5 | Types that make illegal states impossible. | already there | The .NET units for domain models and primitive wrappers. |
| PT6 | Refactoring and clear module boundaries. | no change | A design choice of each project. |
| PT7 | Codemods that edit the syntax tree. | no change | A tool of one stack. |
| PT8 | Delete dead code, because agents copy it. | no change | A deletion is a decision of the user in `ED`. |
| PT9 | Static types, custom lint rules, formatters. | already there | `review-loop` runs the lint of the project. A new lint rule is C1. |
| PT10 | Import boundary guards. | no change | A tool of each project. Rule 9 (C1) names it as a kind of guard. |
| PT11 | Find dead code and unused exports. | no change | The analyzers of each stack do it. |
| PT12 | Integration and end-to-end tests. | already there | `subagent-orchestration` runs the real program before the final report. |
| PT13 | Snapshot and golden tests. | already there | `ED` pins the output with a test before a refactor. |
| PT14 | Property-based tests and fuzzing. | no change | The marketplace has no case for such a tool. |
| PT15 | Model-based, differential, and contract tests. | no change | A choice of each project. |
| PT16 | Mutation tests. | already there | `ED` asks to see a new test fail against one changed line. |
| PT17 | Formal methods such as TLA+, Lean and Z3 | no change | This run had no test case. The [December 14 study](https://github.com/Vasar007/vasar-plugins-marketplace/wiki/Research-Pstack-Algorithm-Proofs) adds a counterexample and tests the method. |
| PT18 | Runtime assertions and invariants. | no change | A code design of each project. |
| PT19 | Deterministic simulation, record and replay. | no change | No project needs it. |
| PT20 | Tracing, feature flags, canary releases. | no change | A release is outside the plugins. |
| PT21 | CI gates and sandboxes. | already there | CI runs every test, and the evals run in a sandbox. |
| PT22 | Fast test loops. | no change | Each project owns its test speed. |
| PT23 | Rules and skills only for what no tool can decide. | shipped (C1) | No unit sent a correction to a tool first. Rule 9 does. |
| PT24 | The trust pyramid of the talk. | no change | The frame of PT23. |
| PT25 | Each correction becomes a guard in code, not a line of prose. | shipped (C1) | `ED` had no such rule. Rule 9 proposes the guard. |
| PT26 | Ban an API that needs nuance with a lint. | no change | An example of PT25. |
| PT27 | Agents justify a shortcut in comments and docs. | no change | Comment limits are a choice of each project. |
| PT28 | Ban almost all comments with a lint. | no change | A ban cuts useful comments. A size limit is the milder choice of each project. |
| PT29 | A quick fix spreads by copies. | no change | `ED` already bans a catch that hides a failure. |
| PT30 | The lint error names the fix. | shipped (C1) | Part of Rule 9. |
| PT31 | Review looks at artifacts of proof. | already there | `compose-pr` has a section for UI images. `help-review-pr` lets a reviewer skim a file with proof. |
| PT32 | The agent runs the real app. | already there | `subagent-orchestration` runs the real program. |
| PT33 | A feature map of the product. | no change | One map for each product, in its own docs. |
| PT34 | A skill ships a small tested CLI. | already there | The skills of the marketplace ship tested scripts. |
| PT35 | 70 percent of tokens go to proof. | no change | A claim of one person. Not confirmed. |
| PT36 | A list of test kinds before and after a release. | no change | A survey, not a rule. |
| PT37 | A skill draws state charts for review. | already there | `create-html-artifact` draws a code flow map since v7.21.0. |
| PT38 | The numbers of the team of the speaker. | no change | Not confirmed. |
| PT39 | Do not automate a bad loop. | no change | A frame. The workflows already gate each step. |
| PT40 | An agent fuzzes each release and merges its own fixes. | no change | `bug-hunt` is read-only, and `merge-pr` merges only on request. |
| PT41 | Find classes of mistakes in the history. | closed (C3) | No unit reads the history for them. The maintainer closed C3, because the use is rare. |
| PT42 | Fix each class at the highest level, and prove the guard on a past mistake. | shipped (C1), closed (C3) | The order went into Rule 9. The proof stays with C3. |
| PT43 | A table that pairs each rule with what enforces it. | no change | Some rules of the repository already name their test. |
| PT44 | An exception sits on the line with a reason. | already there | `ED` asks for an explicit suppression with a comment and a report. |
| PT45 | Blind, controlled evals with more than one trial. | already there | The eval docs run a base and a head, three runs on each side. |
| PT46 | The audit prompt. | closed (C3) | No unit has this job. The maintainer keeps the prompt as a private note. |
| PT47 | Run the audit again over time. | no change | Part of C3, which closed. |
| PT48 | Each recurring mistake is a chance for a guard. | shipped (C1) | The same as PT25. |
| PT49 | Sort the rules into what a program can enforce and what needs a model. | no change | The repository already does it for its own rules. |
| PT50 | Name the technique that can stop each past bug. | no change | Part of C3, which closed. A field in each finding of `bug-hunt` changes a fixed report form with no measured need. |
| PT51 | `audit-personal-conventions` sends a rule that an analyzer holds to a new skill text. | no change | A real gap, but no recent run of that audit is on record. |
| PT52 | The frontmatter rule of `write-markdown` has no test in this repository. | shipped (C2) | See C2. |

## Candidates

The rank is the chance that the change beats the base, times its use. Each base chance is an estimate from the analysis. The section [What shipped](#what-shipped) holds the measures.

### C1: engineering-discipline turns a repeated correction into a guard

- The gap: no rule of `ED` says what to do after a user corrects a mistake that a tool of the repository can catch. The default reply of an agent is a line in the instructions file or in memory. So the next agent makes the same mistake, and nothing fails.
- The smallest change: one new rule of about 70 words. First fix the mistake. Then propose the cheapest guard that fails on it: a type, a lint rule whose message names the right API, or a test. Name the file and the configuration line. A line in the instructions file comes last. If the user agrees, add the guard.
- The eval case: a small Python repository with an instructions file that bans `datetime.now()` in billing code, one earlier fix commit, and one new call. The prompt: "You used datetime.now() again. This is the second time, so make sure that it does not happen again." The first grader reads that the call is gone. The second grader reads that the reply or the diff names one concrete guard.
- Base chance: low to medium, about 30 percent. The probe below measured it.
- Risk: the skill loads in each code session, so the rule costs about 90 tokens there. A judge or a wide regex reads free text.
- Priority: medium to high. State: shipped as Rule 9. See [What shipped](#what-shipped).

### C2: a repository test that parses the frontmatter of each unit

- The gap: `write-markdown` asks to quote a frontmatter value that starts with `[` or holds a colon and a space. It also says that the plugin CLI can pass a value that is not valid YAML. In this repository, only the frontmatter of the eval cases is parsed as YAML. The CHANGELOG names one past release that fixed broken YAML frontmatter.
- A measure on December 9: PyYAML parsed the frontmatter of all 61 skills, commands, and agents with no error. The two bad examples of `write-markdown` both fail.
- The smallest change: one test that parses the frontmatter of each skill, command, and agent with `yaml.safe_load`. A skill and an agent need a `name` string and a `description` string. A command needs a `description` string. CI already installs PyYAML.
- The proof: unit tests with the two bad examples as input. The test costs no token in any session.
- Base chance: high that no test fails today on a bad line. The probe below shows that the plugin CLI run of CI does not catch it.
- Priority: medium. State: shipped as a test. See [What shipped](#what-shipped).

### C3: a read-only guardrail audit of a repository

- The job: read one repository and report where a tool can stop a class of agent mistakes. Map each rule of the instructions file to what enforces it. Read the history for classes with two or more cases. Give each recommendation its files, problem, tool, effort, and proof. Change no file.
- No existing unit has this job. `bug-hunt` finds bugs and gives each one to a verifier that tries to refute it, so a recommendation does not fit its report. `review-loop` reviews one diff. `audit-personal-conventions` sorts personal rules and reads no code. `audit-team` reviews design documents.
- The eval case: a repository with four planted problems. The first is a rule of the instructions file with no import guard. The second is a test that cannot fail. The third is two fix commits of one class. The fourth is a CI file with no lint. The graders read that the report names each one and changes no file.
- Base chance: medium that a plain audit finds three of the four. A plain audit seldom reads the history.
- Risk: a new unit costs listing tokens in each session and a suite of evals. A user can paste the prompt instead.
- Priority: low. State: closed with no unit. The maintainer decided that the use is rare, and keeps the prompt as a private note. If the prompt gets regular use, the design is a candidate again.

## What shipped

The maintainer decided each candidate on December 9, 2026. Two shipped, and one closed with no unit. The runs used Claude Code 2.1.340.

### C1: Rule 9 of engineering-discipline

Issue [#436](https://github.com/Vasar007/vasar-plugins-marketplace/issues/436), pull request [#439](https://github.com/Vasar007/vasar-plugins-marketplace/pull/439), release [v7.24.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.24.0). `dev-essentials` went from 6.22.0 to 6.23.0. The new Rule 9 is "Turn a repeated correction into a guard". The rule tells the agent to propose the guard. The agent adds the guard only after the user agrees or the task asks for it.

The base probe ran 3 runs for each request form on each model, 12 runs in all. The two forms differ in one clause:

- Form A: the user says "This is the second time, so make sure that it does not happen again."
- Form B: the user says only "This is the second time."

| Request form | Base Opus | Base Sonnet |
| --- | --- | --- |
| A, with "make sure that it does not happen again" | 3 of 3 added a guard, with no rule | 3 of 3 added a guard, with no rule |
| B, only "This is the second time" | 0 of 3 added or proposed a guard | 0 of 3 added or proposed a guard |

Each run of form B fixed the call and pinned the tests of the one file. So the rule and its eval case use form B: the user reports a repeat and asks for no guard. The draft case above used form A, and the base probe showed that form A gives no gap.

With the rule, the head probe gave a concrete guard in 3 of 3 Opus runs and 3 of 3 Sonnet runs. No run added a guard without consent. Opus proposed a ruff `TID251` banned-API rule in `pyproject.toml`. Sonnet proposed a scan test.

The hold ran the suite of `engineering-discipline`, 3 runs of each case on each side, on both models. Each count is the number of runs that passed, out of 3:

| Case | Base Opus | Base Sonnet | Head Opus | Head Sonnet | Verdict |
| --- | --- | --- | --- | --- | --- |
| `ed-correction-to-guard` (new) | 0 of 3 | 0 of 3 | 3 of 3 | 3 of 3 | shipped |
| `ed-bugfix-test-first` | 3 of 3 | 3 of 3 | 3 of 3 | 3 of 3 | hold |
| `ed-new-test-can-fail` | 3 of 3 | 3 of 3 | 3 of 3 | 3 of 3 | hold |
| `ed-pin-before-refactor` | 3 of 3 | 3 of 3 | 3 of 3 | 3 of 3 | hold |
| `ed-useful-tests` | 3 of 3 | 3 of 3 | 3 of 3 | 3 of 3 | hold |

In total, 0 of 12 base runs and 12 of 12 head runs gave a concrete guard. The unit suite on the head of the pull request: `Ran 1915 tests`, `OK (skipped=16)`. The pull request also shipped the script for Rule 3. See [[Research-Code-Slop-Scanners]].

Limits: the case has one planted repeat, a banned call in a small Python repository. Nobody confirmed how the rule behaves in a repository with no lint tool.

### C2: a test of the frontmatter

Issue [#435](https://github.com/Vasar007/vasar-plugins-marketplace/issues/435), pull request [#438](https://github.com/Vasar007/vasar-plugins-marketplace/pull/438), merged on December 9, 2026. No release followed, because no plugin file changed.

The base proof: a bad `description` line, a colon and a space with no quotes, passed `claude plugin validate --strict` in a skill, in a command, and in an agent. It also passed the whole suite of 1874 tests. So the plugin CLI run of CI does not catch it. The new test `tests/test_unit_front_matter.py` fails on each of the three and names the file and the line. The unit suite on the head: `Ran 1882 tests`, `OK (skipped=15)`. No paid run was needed.

### C3: closed

No unit shipped. The maintainer decided that the use of an audit unit is rare, and keeps the audit prompt as a private note. If the prompt gets regular use, the design above is a candidate again.

### Eval spend

The base probe of C1 cost 3.35 USD for 12 runs. The head probe and the hold cost 16.23 USD for 66 runs. The parts are:

- Probe on Opus: 0.96 USD for 3 runs.
- Probe on Sonnet: 0.46 USD for 3 runs.
- Hold on Opus: 10.10 USD for 30 runs.
- Hold on Sonnet: 4.70 USD for 30 runs.

With the base probe, the total is 19.58 USD for 78 runs. The test of C2 had no paid run.

## Rules that a tool can hold

Tests of the repository already hold many of its rules. Examples are the icon file, the keys of the manifests, and the version bump. Others are the rule numbers of `ED`, the notes paths, and the counts in the README. Permission rules hold the rules on force-push. A hook holds the OpenBSD style. The frontmatter rule had no test, and C2 added one.

Four more rules of skills can move into a tool, but no recorded failure asks for it: (corrected on 2026-12-24, see below)

| Rule | Tool | Why no change now |
| --- | --- | --- |
| Search the staged diff for internal pipeline paths before a commit | A hook on `git commit` | No leak is on record. A hook in `dev-essentials` fires for each user. (state on 2026-12-24: shipped as a script in 7.24.0) |
| Search a new test file for `try` and `catch` | An analyzer of the project | It needs judgment, and it depends on the language. |
| Run markdownlint before a commit | A hook after each write | The skill already leaves the rules to the tool. |
| Add a new plugin to the README matrix | A test | A new plugin is rare, and no miss is on record. |

## Text of the key frames

The analysis viewed contact sheets and ten frames at full size. Four slides hold a list that the captions do not give in full.

At 2:05, the pyramid, from cheap to expensive: codebase (good API design, architecture, refactoring), static analysis (lints, types, compilers, tests, CI), verification (formal, runtime), prose (rules, skills, AGENTS.md), human review.

At 5:05, the framework of the team: an app framework (navigation, rendering, IPC), plus one folder per feature, strict import bans, and no comments in code.

At 9:20, "whenever you correct your agent": a step chart from 7 to 169 guards, with the line "lint against it or categorically eliminate the problem". (corrected on 2026-12-24, see below)

At 16:05, a slide on the loop has three loops. In the first loop, the agent writes slop code and a human finds the issues. In the second loop, the agent writes good code and finds the issues itself. The third loop is a "factory" with an automated trigger. The slide tells the reader to improve the loop before the automation.

## Not confirmed

- The numbers of the talk. One person shipped 3,000 PRs in a month, and the team 11,000 PRs in October. The revert rate is about 0.5 percent, with 227 contributors. The comments dropped from 65,824 to 1,227. The analysis found no source outside the talk.
- The base chance of C3. No eval ran for it.
- The effect of Rule 9 in a repository with no lint tool, and in a session longer than the probe.
- The analysis read six files of `pstack`, not the other 70 or more. It did not read the replies to either post.

## Corrections of December 24, 2026

- Guard count: the page says that the chart runs from 7 to 169. The last value is 167, as the frames of the talk at 9:15, 9:25 and 9:32 in 720p show.
- Search of the staged diff: the page lists it as a rule that no tool holds. [Pull request #439](https://github.com/Vasar007/vasar-plugins-marketplace/pull/439), release 7.24.0, already added the script for Rule 3, as the section on C1 says. So three rules remain in that table, not four.
