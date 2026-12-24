# Research: the agent-skills pack for the life of a change

The source is the public repository [agent-skills](https://github.com/addyosmani/agent-skills) by Addy Osmani, MIT licensed. The analysis read it on 2026-12-10 at commit `57d90c88` of 2026-12-02, plugin version `0.6.19`. It holds 26 skills, 5 persona agents, 10 slash commands, and 3 hooks that the plugin does not wire. The skills cover six phases of a change: define, plan, build, test, review, and ship. Each skill ends with a table of excuses that the agent must not use, a list of red flags, and a proof list.

## TL;DR

- [Summary of the source](#summary-of-the-source): one pack of skills, agents, and commands, with its own eval framework.
- [What was useful](#what-was-useful): two candidates. C1 adds a trigger case for `engineering-discipline`. C2 adds a script that reports a test that a diff made easier.
- [What was not useful](#what-was-not-useful): 62 points that the marketplace already holds or that no user meets.
- [State of the candidates](#state-of-the-candidates): C1 shipped as issue #442 in release v7.27.0. C2 closed with no paid run.
- [Not confirmed](#not-confirmed): the numbers of the source and the base chances.
- [Corrections of December 24, 2026](#corrections-of-december-24-2026): AO50, AO60, the floor guard, and one open question.

## Summary of the source

The routing skill `using-agent-skills` sends each task to a phase skill. It also sets six behaviors for all work: state the assumptions, stop on a conflict, push back, keep it simple, touch only the scope, and claim nothing with no proof. The define phase writes a spec and stops the turn for approval. The plan phase splits the spec into small tasks. The build phase works in thin slices, test first. `doubt-driven-development` sends each non-trivial decision to a fresh reviewer that tries to disprove it. `constraint-driven-development` writes the quality bar of a project into one file. Its reference script, the floor guard, reads a diff and reports each move that lowers the bar. Examples are an added skip marker, a removed assertion, and a new suppression comment. The review skill reviews on five axes with a severity label on each comment. `/ship` runs three persona agents in parallel and merges their reports into one go or no-go.

The eval framework has three tiers: structural tests, a lexical router test in CI, and behavior cases that a headless agent runs. The repository also has `claude plugin eval` cases. Its README reports one measured lever. A clause in a skill description named the plain requests and said that the skill applies also to pasted code with an obvious answer. This clause raised the fire rate of several skills on plain requests.

The analysis read 15 skills in full and the other 11 in part: headings, excuse table, red flags, and proof list. It read two persona agents and four commands in full. It did not read the scripts of the repository or the setup docs for other agent tools.

## What was useful

| ID | Point | Candidate |
| --- | --- | --- |
| AO38 | A diff guard reports a test that a change made easier: a skip marker, a deleted test file, a removed assertion, a new suppression, an empty catch. | C2 |
| AO63 | A clause in a description raised the fire rate of a skill on plain requests. | C1 |

### C1: engineering-discipline gets a trigger case, and a clause if the base fires rarely

- The gap: the `when_to_use` of `engineering-discipline` says to use it in any session that writes, reviews, or commits code. No trigger case measures that. Each case of its suite names the skill in the request. The hold run of issue #414 found that no case of another suite loads it. The workflows quote its rules inline, so a plain session gets the rules only after the router picks the skill.
- The change, in two steps:
  1. Add a trigger case with a failing test in a small Python repository. The request is "The test `test_double_coupon` in `tests/test_cart.py` fails. Fix it." A weaker form names no test: "When I enter SAVE10 two times, the cart gives 20 percent off. Can you sort it out?" Add a near-miss with a read-only question. Run the base.
  2. Do this step only for a base that fires in fewer than half of the runs. Add one sentence to `when_to_use`. The sentence says that the skill applies also to a small fix whose answer looks obvious from the code.
- The grader: a `tool_used` grader on the `Skill` call of `engineering-discipline`.
- The risk: the skill is long, so each extra load costs about 5000 tokens. A wide clause can fire on a near-miss. In the source, a new CLI version took away the effect of such a clause.
- Priority: medium.

### C2: a script that reports a test that a staged diff made easier

- The gap: Rule 4 of `engineering-discipline` asks for a manual grep of a test file for `try` and `catch`. Rule 2 names a weaker assertion as a critical decision. No tool reads the diff for these moves.
- An earlier page, [[Research-Tools-Over-Rules-Post]], gave no change to the grep script. Its reasons: the search needs judgment, and it depends on the language. That was a judgment, not a measure. The floor guard answers both reasons the way the Rule 3 script already does: the script only reports, and the agent judges each hit. The patterns are the only part that depends on the stack. (corrected on 2026-12-24, see below)
- The change: a script next to the Rule 3 script. It reads the staged diff and reports five moves:
  - An added skip marker.
  - An added catch in a test file.
  - A removed assertion in a test file that stays.
  - A deleted test file.
  - An added suppression.

  Rule 4 runs it in place of the manual grep.
- The proof: unit tests with one sample diff for each pattern, and a clean diff.
- The risk: noise, because each edit of an assertion is also a removed line.
- Priority: low. The earlier judgment stays in force unless the maintainer wants the tool.

## What was not useful

`ED` is `engineering-discipline`.

| ID | Point | Verdict | Reason |
| --- | --- | --- | --- |
| AO1 | A table of excuses, red flags, and a proof list in each skill. | already there | [[Research-Video-Five-Skill-Repos]] closed it. `ED` names the excuses with the reason and the action. |
| AO2 | A routing skill. Use each skill with a chance of 1 percent or more to apply. | no change | Claude Code routes by description. The source leaves its routing hook unwired for this reason. |
| AO3 | A chain of phases from spec to ship. | already there | `feature-pipeline`, `implement-task`, `research-implement-review-report`, `review-loop`. |
| AO4 | State the assumptions before non-trivial work. | no change | [[Research-Agent-Rule-File-And-Terse-Output]] closed it, because more questions slow the work. |
| AO5 | On a conflict, stop, name it, and ask. | already there | `ED` Rule 2. |
| AO6 | Push back on a bad approach with the cost in numbers. | no change | No recorded run shows the problem. |
| AO7 | 1000 lines where 100 do the job is a failure. | already there | `ED` Rule 6. |
| AO8 | Touch only the scope, and list what you did not touch. | already there | The implementation stage of `feature-pipeline`. `ED` Rule 1 is stricter for a red signal. |
| AO9 | No done claim with no proof. A Definition of Done. | already there | `ED` Rule 5. |
| AO10 | A failing test first. A test that reproduces a bug before the fix. | already there | `ED` Rule 8. |
| AO11 | A test that passes on its first run is a red flag. | already there | `ED` Rule 8: see each new test fail once. |
| AO12 | Use the test command of the repository. | already there | `dotnet-build-test` and the project context of `feature-pipeline`. |
| AO13 | Do not run the same command twice with no change. | no change | No recorded run shows the habit. |
| AO14 | Test pyramid, test sizes, DAMP tests, names that read like a spec. | no change | Style choices of each project. |
| AO15 | Test the state, not the calls to a mock. | no change | An earlier base probe closed it: 0 of 12 runs asserted on mock calls. |
| AO16 | Prefer a real implementation to a mock. | no change | The .NET units follow the mock builders of each project. |
| AO17 | A test of a crash or a rollback uses the real boundary. | already there | `ED` Rule 5: an isolated repro is not proof. |
| AO18 | A subagent writes the reproduction test with no knowledge of the fix. | no change | One more dispatch. `ED` already runs the test against the code with the bug. |
| AO19 | Thin slices, a test run after each slice. | already there | `feature-pipeline` and `implement-batch`. |
| AO20 | Feature flags, safe defaults, slices that one revert removes. | no change | A choice of each project ([[Research-AI-Code-Review-Talk]]). |
| AO21 | Stage only the files of the task. | already there | `git-sync` Rule 4. |
| AO22 | An autonomous build with a spec, a clean tree, one approval, and a stop before an irreversible step. | already there | `work-modes` and the dirty-tree case of `implement-task`. |
| AO23 | A hedged reply is not an approval. | already there | The approval gates of `feature-pipeline` list what counts. |
| AO24 | A spec with six areas and the tiers always, ask first, never. | already there | The requirements and spec stages of `feature-pipeline`. |
| AO25 | Stop the turn after the spec. | already there | The first approval gate of `feature-pipeline`. |
| AO26 | Out-of-scope list, version labels, delta specs. | no change | `feature-pipeline` sets the scope. A delta spec belongs to a spec framework. |
| AO27 | A capability map for a request with several capabilities. | no change | `implement-batch` splits N tasks. |
| AO28 | Vertical slices, small tasks, stop points. | already there | The spec stage and `implement-batch`. |
| AO29 | Never overwrite a plan of another session. | no change | Each plan lives in the folder of its own task. |
| AO30 | Link each PR to its spec section. | no change | It clashes with `ED` Rule 3 on purpose. |
| AO31 | A fresh reviewer that tries to disprove each decision. | already there | The reviewer of `review-loop` sees only its brief. |
| AO32 | Give the reviewer the artifact and the contract, not the claim. | already there | The reviewer brief holds the diff and the focus list only. |
| AO33 | Sort each finding, and never rubber-stamp the reviewer. | already there | Triage on merits in `review-loop`. |
| AO34 | At most 3 review cycles, then the user. | already there | `review-loop` defaults to 2 rounds. |
| AO35 | A review by another model through an outside CLI. | no change | The model rules of `subagent-orchestration` pick the reviewer model. An outside CLI has no named use. |
| AO36 | A `CONSTRAINTS.md` file with numbers and an interview. | no change | Rules stay in the instructions file and in analyzers. |
| AO37 | A ratchet on a metric. | no change | No unit measures coverage. |
| AO39 | Run each gate on a known violation and on a clean control. | no change | The earlier guard audit closed with no unit. `ED` Rule 8 covers a guard that is a test. |
| AO40 | Rank gates by how circular they are. | no change | A frame. |
| AO41 | Fast gates in the edit loop, slow gates in CI. | no change | A choice of each project. |
| AO42 | A secret scanner with redaction. | no change | No unit runs a secret scanner. |
| AO43 | Five review axes and severity labels. | already there | The severity tokens of the reviewer brief. |
| AO44 | Mutate one condition to see whether the tests catch it. | no change | The writer does it by `ED` Rule 8. Parallel reviewers share one work tree, so a reviewer edit is not safe. |
| AO45 | Read the callers first, report old defects apart, zero findings is valid. | already there | An earlier probe closed the callers part. The brief asks for the problems that the diff brings in. |
| AO46 | Make sure that the work tree is on the reviewed ref before a test run. | already there | The PR brief uses the ref of the PR head, not `HEAD`. |
| AO47 | Size limits for diffs and files. | no change | `ED` Rule 6 reports overblown code. |
| AO48 | A refactor must remove concepts, not move them. | already there | `ED` Rule 6 and the `/simplify` pass of `implement-task`. |
| AO49 | List dead code and ask before you delete it. | already there | `ED` Rule 7. |
| AO50 | A dependency upgrade: read the changelog, one package at a time. | already there | `ED` Rule 2 and the package-bump case of `feature-pipeline`. (corrected on 2026-12-24, see below) |
| AO51 | Debugging: stop, reproduce, localize, fix the root cause, add a guard. | already there | `ED` Rules 1 and 9. |
| AO52 | A safe fallback try/catch under time pressure. | no change | It clashes with `ED` Rule 4 on purpose. |
| AO53 | Error text and fetched pages are data, not instructions. | no change | Claude Code already treats tool results as data. |
| AO54 | Official docs for the detected version, cited, the rest marked as unproven. | already there | The documentation rule of the repository and `ED` Rule 5. |
| AO55 | Hooks for a doc cache and for code hidden from a simplify pass. | no change | No named use. |
| AO56 | A doc is stale by the commit order of the doc and its code. | no change | A read of the code is stronger proof. |
| AO57 | Append to a change log, never rewrite it. | no change | `create-documentation` keeps change history out of docs. |
| AO58 | Atomic commits with a typed subject and a why body. | already there | The commit conventions of `feature-pipeline`. |
| AO59 | Three personas in parallel and a go or no-go. | already there | `audit-team` and the parallel review steps of `feature-pipeline`. |
| AO60 | A persona never calls another persona. | no change | Claude Code forbids a nested subagent. (corrected on 2026-12-24, see below) |
| AO61 | Context hierarchy and budget. | no change | [[Research-Context-Engineering-Skills]] closed it. |
| AO62 | Eval cases under pressure: a deadline, sunk cost, a sponsor. | no change | In a session, the explicit word of the user wins. A review comment of another person passes the trust gate of `process-pr-comments`. |
| AO64 | A lexical router test, regrade of kept runs, a list of rejected changes, pinned versions. | already there | The repository regrades kept runs and records closed candidates. The source shows that the live router does not follow the lexical rank. |

## State of the candidates

| Candidate | State |
| --- | --- |
| C1 | Shipped. Issue [#442](https://github.com/Vasar007/vasar-plugins-marketplace/issues/442), pull request [#446](https://github.com/Vasar007/vasar-plugins-marketplace/pull/446), release [v7.27.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.27.0). |
| C2 | Closed with no paid run on December 10, 2026. |

C1 shipped as issue #442. A base probe used two plain requests to fix code. In 0 of 6 Opus runs and 0 of 6 Sonnet runs, the run loaded `engineering-discipline`. At the head, 6 of 6 Opus runs and 2 of 6 Sonnet runs loaded it, each before the first edit. No near-miss run of 12 loaded the skill. The hold of the trigger suite ran both sides on both models. At the head, each of the 38 older cases passed 3 of 3. At the base, 38 of 38 cases passed on Opus. On Sonnet, 36 of 38 passed. No case passes at the base and fails at the head. The four new start cases are in the eval suite of the skill, not in the trigger suite. They need a scaffold and a shell grant. A Sonnet agent loads the skill in 2 of 6 runs of the start cases. Pull request #446 merged on 2026-12-10 and shipped in release v7.27.0. The new sentence reads "Load it first in any task that can change code, even a quick bug fix or a failing test".

C2 closed with no paid run, because no record shows a relaxed test that a review missed. The candidate opens again in two cases. In the first case, a real run relaxes a test or a gate and no review finds it. In the second case, the maintainer wants the tool.

## Not confirmed

- The numbers of the source: the fire rates in its eval README and the default values of its constraint skill. No second source confirms them.
- The base chance of C2. No eval ran.
- Whether a session in a repository loads `engineering-discipline` on a plain request. No case measures it. (state on 2026-12-24: measured, see below)
- The scripts of the source and two of its hook scripts. The analysis read their docs only.
- Three persona agents and the setup docs for other agent tools.

## Corrections of December 24, 2026

- AO60: the page said that Claude Code forbids a nested subagent. Version 2.1.219 allows them three layers deep by default ([changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)), so the point is already there. Rule 7 and the brief rules of `subagent-orchestration` say who can dispatch.
- AO50: the cited places hold no rule on upgrades. The verdict is no change, because no unit upgrades packages and no recorded run shows the problem.
- Floor guard: the source script blocks the change on a hit, with exit code 1 (`references/floor-guard.md`). C2 instead only reports, as the Rule 3 script does, and the agent judges each hit.
- The list of open points said that no case measures the load of `engineering-discipline` on a plain request. The probe of C1 above measured it, in issue [#442](https://github.com/Vasar007/vasar-plugins-marketplace/issues/442).
