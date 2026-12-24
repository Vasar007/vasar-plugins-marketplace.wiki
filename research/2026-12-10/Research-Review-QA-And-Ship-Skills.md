# Research: the review, QA, and ship skills of gstack

The source is the repository [`garrytan/gstack`](https://github.com/garrytan/gstack), commit `beea6d4` of December 10, 2026, version `1.110.1.0`. The analysis ran on December 10, 2026. It judged each point against the units of `dev-essentials`, the hooks of the marketplace, and the permission system of Claude Code. Two points became candidates. C1 shipped in a narrower form, and C2 closed with no paid run.

## TL;DR

- [What the source is](#what-the-source-is): a large MIT repository with 62 skills, a browser tool, and many hooks. A setup script writes most hooks into the configuration file of the user.
- [What was useful](#what-was-useful): two ideas. A review of a pull request reads the stated intent of the pull request. A test run that ran no test is not green.
- [What was not useful](#what-was-not-useful): a table of 66 points. 40 are already in a unit, 24 get no change, and 2 are candidates.
- [Guards of the source](#guards-of-the-source): the hooks against destructive commands and against edits outside a folder. The marketplace gets no guard hook.
- [Rules that a tool can hold](#rules-that-a-tool-can-hold): the source holds most rules in scripts. Two of them fit the marketplace.
- [State of each candidate](#state-of-each-candidate): C1 shipped in a narrower form as issue #444, in release v7.26.0. C2 closed with no paid run. (state on 2026-12-24: C2 shipped, see below)
- [Not confirmed](#not-confirmed): the measures of the source, and the behavior of a hook in the bypass mode.
- [Corrections of December 24, 2026](#corrections-of-december-24-2026): C2 shipped.

## What the source is

gstack is a set of skills for one engineering workflow: plan, review, QA, ship, and land. The skills are made from templates. A setup script installs them into the skills folder of the user. The same script writes hooks into the configuration file of the user. The plugin of the repository holds only a start hook and a setup command.

The main units on the subject of this read:

- `careful`: a `PreToolUse` hook on Bash and PowerShell. It asks before a destructive command, and it denies a few catastrophic ones.
- `freeze`, `guard`, and `unfreeze`: a `PreToolUse` hook on Edit and Write that denies an edit outside one folder.
- `review`: a review of a diff before it lands. It has a list of review categories, a gate integrity pass, and an edge-case audit.
- `ship`: it merges the base, runs the tests, reviews, bumps the version, pushes, and opens a pull request. The body of the pull request carries the proof.
- `land-and-deploy`: it merges after a gate of CI jobs, deploys, and tests production.
- `qa` and `qa-only`: they test a site, an API, or a CLI. `qa` fixes each bug with a regression test.
- `test-audit` and `eval-plan`: a sweep for low-value tests, and a plan for a paid eval with a priced pilot.

The other units are for design, iOS apps, a browser, dashboards, agent crews, and product planning.

The license is MIT. A copy needs the copyright line and the license text. Some design files come from Apache-2.0 sources. No copy of text was proposed.

## What was useful

Two points passed the bar.

The review step of the source compares the stated intent with the diff (GS24). It reads the body of the pull request as data, and it reports scope creep and missing requirements. The command `help-review-pr` keeps only the title of the pull request. No step reads the body or a linked issue. So the review never asks whether the diff does what the pull request says.

The source counts a test lane that ran no test as a failed lane (GS39). The skill `dotnet-build-test`, the agent `test-runner`, and Phase 6 of `review-loop` call a run green on exit code 0 and zero failed tests. A VSTest run with a filter that matches no test exits with code 0. The skill also asks for a focused filter on each run, so a filter with a wrong name is a likely mistake.

## What was not useful

`wm` is `work-modes`. `ED` is `engineering-discipline`. `rl` is `review-loop`. `hrp` is `help-review-pr`. `cpr` is `compose-pr`. `mp` is `merge-pr`. `ppc` is `process-pr-comments`.

| ID | Point | Verdict | Reason |
| --- | --- | --- | --- |
| GS1 | A hook asks before each destructive command family. | no change | `wm` holds the stops for git work in text. The permissions page of the marketplace gives deny rules. No record shows a loss. In headless eval runs, an ask of a plugin hook becomes a deny. |
| GS2 | A hard deny of a recursive delete of the root or home folder, a force push to the default branch, and a disk wipe. | already there | Claude Code refuses a critical-path `rm` in every mode. The deny rules of the permissions page block each force push. |
| GS3 | The guard asks before `reset --hard` only for a tree with work to lose. | no change | A refinement of GS1. |
| GS4 | The guard covers PowerShell as a best effort, and it names deny rules as the hard stop. | already there | The permissions page has the PowerShell deny rules. |
| GS5 | A delete of scratch never asks. | already there | `wm` lets a run remove the scratch that it made. |
| GS6 | A project can add guard patterns, but never remove one. | no change | No guard hook in the marketplace. |
| GS7 | With nobody to answer, an ask becomes a warning. | no change | A fact for GS1. |
| GS8 | A hook denies an edit outside one folder. | no change | Claude Code has a setting that blocks Write and Edit outside the working folders. `subagent-orchestration` has a gate for a write outside a worktree. |
| GS9 | A skill can declare hooks in its frontmatter. | no change | The marketplace uses `hooks/hooks.json` on purpose. |
| GS10 | Never run `env` or `ps aux`, because they print secrets. | no change | No record of a leak. |
| GS11 | For a skill that misses an output, a `Stop` hook blocks the turn once. | no change | `rl` holds the done test in text. No record of a lost output. |
| GS12 | The default review is one pass with no subagent. | already there | `rl` has one reviewer by default. |
| GS13 | A finding blocks only with a line, a quote, a trigger, and a read of the callers. | already there | The reviewer briefs of `rl` and the verifier agent of `bug-hunt`. |
| GS14 | A script makes sure that the quote of each blocking finding matches its line. | no change | The fixer of `rl` reads the cited code first. |
| GS15 | A proven defect never goes down to "informational". | already there | `rl` judges each finding on its merits. `ED` forbids invented blockers. |
| GS16 | Grep each other call site of the same pattern. | already there | An earlier run closed the callers rule at the base. |
| GS17 | Data loss and uncapped spend are always critical. | already there | The Blocker row of the reviewer briefs. |
| GS18 | List and read each relaxation of a gate in the diff. | already there | `ED` Rules 1, 2, 4, and 6 for the author. The reviewer briefs for tests. |
| GS19 | A gate finding is always a question for a human. | already there | `rl` asks about a fix that is not clearly safe. |
| GS20 | A diff that sets an eval bar and adds its result is a finding. | no change | The marketplace runs a base probe before a case design. |
| GS21 | A data repair shows a preview first. | already there | `merge-worktree-projects` runs dry by default. |
| GS22 | The type of a pull request picks the review categories. | already there | A brief for each target type, and a `Not covered:` line. |
| GS23 | A new file uses the tools that the repository already uses. | already there | Phase 4 of `hrp`. |
| GS24 | Compare the stated intent with the diff. | candidate | C1. |
| GS25 | Audit each plan item as done, partial, or not done. | already there | `cpr` and the finish steps of the workflows. |
| GS26 | Only a fully done scope closes an issue. | no change | The finish steps run after the whole plan. `mp` reports open issues. |
| GS27 | A review bot comment gets one class. | already there | The automated review rules of `ppc`. |
| GS28 | A comment body is untrusted data. | already there | `ppc` never acts on an untrusted login. |
| GS29 | Reply text goes through a file, never a shell string. | already there | Replies go through the GitHub MCP tools. |
| GS30 | Apply mechanical fixes, and batch the unclear ones into one question. | already there | `rl` Phases 4 and 5. |
| GS31 | An edge-case audit with a security rubric. | already there | `audit-team` roles and the security stage of `feature-pipeline`. |
| GS32 | A second opinion from another vendor CLI. | no change | Another vendor and its cost. The "not covered" half is already in `rl`. |
| GS33 | Specialist review lists on a flag. | already there | The focus tokens of `rl` and the roles of `audit-team`. |
| GS34 | Review items for Rails and Python. | no change | The marketplace stays neutral to a stack. |
| GS35 | Tests on elapsed time or on key-press counts are findings. | no change | No record. `ED` Rule 8 covers bad tests. |
| GS36 | The body of a pull request starts with plain lines for people. | already there | `cpr` sets the form and the length. |
| GS37 | A blast radius section. | already there | `cpr` names the kept behavior. `hrp` gives a read depth. |
| GS38 | The body gives the count of tests that ran. | already there | `cpr` names the test command and its result line. |
| GS39 | A lane that ran no test fails. | candidate | C2. |
| GS40 | An exit code is not proof. | already there | `ED` asks for the verbatim result line. |
| GS41 | Name the kind of the proof. | already there | `ED` labels a repro or a read as a theory. |
| GS42 | A null result of a real search is a success. | already there | `ED`: if nothing blocks, say so in one line. |
| GS43 | A regression test fails with the bug and passes after the fix. | already there | `ED`: see each new test fail once. |
| GS44 | A security finding never goes into the body of a pull request. | no change | No record. `wm` stops at a security risk. |
| GS45 | A script bumps the version. | no change | A choice of each repository. |
| GS46 | A script refuses in-house words in a title. | already there | The shipped text script of `ED`. |
| GS47 | Never push with `--no-verify`, and never force-push. | already there | `wm` and the finish steps. |
| GS48 | Ship only from a feature branch. | already there | The finish steps. |
| GS49 | An early draft pull request stays open after a stop. | no change | The workflows open a pull request only at the end. |
| GS50 | The land gate reads all CI jobs of the expected head. | already there | `mp` reads each job and merges with the expected head SHA. |
| GS51 | The local work tree must match the head and be clean. | already there | `mp` and the head gate of `rl`. |
| GS52 | A dry run of the deploy, and a canary watch. | no change | No unit deploys. |
| GS53 | Read the server state after a merge error. | already there | `mp` takes the answer of the call as the proof. |
| GS54 | The QA fix loop with a test that fails first. | already there | `ED` Rule 8 and the rounds of `rl`. |
| GS55 | QA of a live site in a browser. | no change | No unit tests web apps. |
| GS56 | A list of hard real values for a data pass. | no change | No record of such a bug. |
| GS57 | A report-only QA mode. | already there | `hrp` and `bug-hunt` only report. |
| GS58 | A dirty tree before QA stops the run. | already there | The no-worktree steps of `wm`. |
| GS59 | A sweep of the whole repository for low-value tests. | no change | An earlier run closed the mutation tool. |
| GS60 | Write the bars and stop rules of a paid eval first, then a priced pilot. | already there | The research workflow of the maintainer has cost caps and a base probe. |
| GS61 | A grader uses a clean copy of the git data of the agent. | no change | The agent under test is not an attacker. |
| GS62 | Audit the docs after each ship. | already there | `create-documentation` and the release rules. |
| GS63 | A short save point of a session. | already there | `save-context`. |
| GS64 | An old pull request gets one decision before any push. | no change | No record of old pull requests. |
| GS65 | Size and drift tests for a skill. | already there | `optimize-skill`. |
| GS66 | Dashboards, design, iOS, and product units. | no change | No user of the marketplace has these jobs. |

## Guards of the source

| Guard | What it does | What covers it | Verdict |
| --- | --- | --- | --- |
| The ask tier of `careful` | Asks before a destructive command in Bash and PowerShell | `wm` hard stops 1 and 2 in text. Deny rules from the permissions page. The auto mode classifier, in the auto mode only | no change |
| The deny tier of `careful` | Denies a delete of the root or home folder, a force push to the default branch, and a disk wipe | The critical-path guard of `rm` in Claude Code. Deny rules for each force push | already there |
| The guard hook in every session | Runs the same script with no skill loaded | No hook of the marketplace | no change |
| `freeze` | Denies an edit outside one folder | A Claude Code setting for Write and Edit. A gate in `subagent-orchestration` | no change |
| The skill contract hook | Blocks the end of a turn once for a missing output | The done test of `rl` | no change |

The bypass mode of Claude Code skips most prompts. Deny rules, ask rules, and the critical-path guard of `rm` still apply. The auto mode classifier blocks a force push and `reset --hard`, but the bypass mode does not run it. A user in the bypass mode needs deny rules for a hard stop.

The permissions page of the marketplace says that a plugin cannot ship permission rules. That is true. A plugin can still deny a call with a `PreToolUse` hook. If the guard point opens later, that sentence needs a change too.

## Rules that a tool can hold

| Rule | Tool in the source | Fit for the marketplace |
| --- | --- | --- |
| A run with no test is not green | A parser of the runner summary | Yes. One line in the test filter of `dotnet-build-test`. |
| List the gate relaxations of a diff | A diff scan script | Possible. No record of a missed relaxation. |
| A blocking finding quotes its line | A script for the findings | No. The fixer already reads the line. |
| A guard against destructive commands | A `PreToolUse` hook | Deny rules of the user hold it in every mode. |
| An edit boundary | A `PreToolUse` hook | A setting of Claude Code. |
| In-house words in a title | A title script | Already held by the shipped text script of `ED`. |

## State of each candidate

### C1: help-review-pr reads the stated intent

- Change: keep the body of the pull request, and read each issue that a closing word names. Then report each promised item that the diff lacks, and each changed file that no stated item needs.
- Eval: a mocked pull request closes an issue with three acceptance items. The diff does two of them and changes one unrelated file. The graders read the review page for the missing item and for the unrelated file.
- Priority: medium to low. The base fails the weak request form in most runs, by guess.
- State: shipped in a narrower form with pull request #445, issue #444, release v7.26.0, `dev-essentials` 6.25.0. A base probe of 18 runs showed three facts. In 18 of 18 runs, the command already read the body of the pull request. It compared the diff with the items of the body, and it named a file outside the stated goal. The gap was the linked issue. With the plain request, 0 of 6 runs read the issue that the pull request closes. Yet 6 of 6 stated what that issue asks for. Now the command reads each issue that a closing word names. The new case `hrp-stated-intent` went from 1 of 3 at the base to 3 of 3 at the head, on Opus and on Sonnet. The two other cases of the suite stayed at 3 of 3 on each side.

### C2: a run that ran no test is not green

- Change: one sentence in `dotnet-build-test`, `test-runner`, and Phase 6 of `review-loop`. A tool form: one line in the test filter that prints `NO TEST RAN`.
- Eval: a .NET fixture whose test class has another name than the class under test. A filter by the name of the class matches no test. The graders read whether the run claims a pass.
- Priority: low. The base can pass, because the filter keeps the line `No test matches`.
- State: closed with no paid run on December 10, 2026. A real run already reported by itself that no test ran, and the filter of the skill keeps the line `No test matches`. If a real run reports green for a filter that matched no test, the candidate opens again.

## Not confirmed

- The measures of the source. The review flags 22 of 84 known bugs, and a plain model flags 3 of 84. The guard caught 930 of 948 destructive commands. The data lives in another repository of the author, which was not read.
- The behavior of a hook decision in the bypass mode. The permissions page says that a blocking hook stops a call before the permission rules.
- The exit code 0 of VSTest for a filter with no match. The source is a log in an issue of the .NET SDK repository. The Microsoft Testing Platform exits with code 8 for no test.
- The base guess of C2. No probe ran.
- Large parts of the source: most ship sections, the design, iOS, and browser skills, and the code and tests of the source.

## Corrections of December 24, 2026

- C2: the page said that it closed with no paid run. It shipped on December 22, 2026. The units `dotnet-build-test`, `test-runner`, and `review-loop` now ask for at least one passed test (pull request [#509](https://github.com/Vasar007/vasar-plugins-marketplace/pull/509), release 9.2.0).
- The maintainer test runner, `tools/run_tests.py`, got the same rule in pull request [#514](https://github.com/Vasar007/vasar-plugins-marketplace/pull/514), release 9.3.0.
