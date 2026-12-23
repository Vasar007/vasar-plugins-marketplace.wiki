# Rethinking Claude Code best practices

[Lydia Hallie, claude.dev](https://claude.dev/blog/rethinking-claude-code-best-practices/), December 16, 2026. First read on December 21 and 22, 2026. Read again in full on December 23, with the official docs behind each point.

The article moves the best practices from the prompt to the setup. A person no longer steers, approves and tests each step. So the model, the tool or the environment has to do it. One question decides which rule needs a program: if Claude gets it wrong once, can you take it back?

Contents: [what was useful](#what-was-useful), [changes in the marketplace](#changes-in-the-marketplace), [decision for each point](#decision-for-each-point), [notes on three points](#notes-on-three-points), [outside the marketplace](#outside-the-marketplace), [limits](#limits).

## What was useful

The article names six kinds of text that you can usually remove from `CLAUDE.md`:

| Text | Reason in the article |
| --- | --- |
| A description of the code, such as the folder structure | Claude reads the code, and the description gets old. |
| "Think hard" or "be thorough" | The effort level sets that now. |
| IMPORTANT and MUST in capitals | Claude applies such a rule too widely. Write a normal sentence. |
| Step lists | If Claude knows the goal, it picks the steps. A real procedure fits better in a skill. |
| Fixes for an old mistake | An older model probably made it. See whether it returns. |
| Anything that a tool can test | A linter or a hook does it every time. |

Other points that we compared with the skills:

- Give the reason with a rule. The reason also shows where the rule does not apply.
- A "never" in a prompt is no guarantee. If a rule must hold, use a deny rule, a hook or a CI check.
- A deny rule for Bash matches only the text of the command. The same action in another form can pass.
- Write the acceptance tests first, and protect them from edits by the agent.
- A command hook stops the turn from ending only with exit code 2. Other error codes count as a broken hook, and the session ends.
- GitHub reports a skipped job as [Success](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/collaborating-on-repositories-with-code-quality-features/troubleshooting-required-status-checks). So a required job must have no condition.
- Limit the minor findings of a reviewer. One pull request of the team went through more than fifty rounds of review and fixes in one night.
- Project threads in the cloud do not load the deny rules and hooks of the repository. CI has to catch the rest.

The article also reports a study with 1,053 paid testers. About 14 percent of them noticed a planted dangerous command. Auto mode blocked 89 percent of the same commands. The article says that this does not show how often such a command occurs in normal work.

## Changes in the marketplace

- [PR 509](https://github.com/Vasar007/vasar-plugins-marketplace/pull/509) removed step lists and old fixes. It cut the Markdown text of the changed files by 37 percent.
- [PR 514](https://github.com/Vasar007/vasar-plugins-marketplace/pull/514) moved four checks into scripts and CI. See [the run report](https://github.com/Vasar007/vasar-plugins-marketplace/wiki/Research-Run-Report#scripts-in-place-of-text).
- The words in capitals stayed. The skill, command and agent files held 19 of them before the run and 14 after it.

The second read gave no new candidate.

## Decision for each point

Line numbers are from commit [`6eaa32b5`](https://github.com/Vasar007/vasar-plugins-marketplace/tree/6eaa32b5). `S/` is `essentials/dev-essentials/skills/`. "Outside" means that the point belongs to a repository or to the setup of a user.

| ID | Point | Verdict | Place or reason |
| --- | --- | --- | --- |
| BP1 | Remove descriptions, capitals, step lists and old fixes | Already there | PR 509, and the rule in `S/optimize-skill/SKILL.md:17` |
| BP2 | Run `/doctor prompt-audit` again for each new model | Outside | A command of the user |
| BP3 | Give the reason with each rule | No change | No recorded run failed because a reason was missing |
| BP4 | Sort each hard rule into a deny rule, a hook, a CI check or judgment | Already there | PR 514. `S/engineering-discipline/SKILL.md:92` turns a repeated mistake into a guard |
| BP5 | Let auto mode approve commands | Outside | A plugin cannot set the permission mode |
| BP6 | Remove old allow rules | Outside | They are in the settings of the user |
| BP7 | Deny commands that throw away uncommitted work | No change | See [lost work](#deny-rules-for-lost-work) |
| BP8 | Deny reads of files with secrets | Outside | The [permissions guide](https://github.com/Vasar007/vasar-plugins-marketplace/blob/main/docs/permissions.md) does not cover it. The paths depend on the user |
| BP9 | A Bash rule matches only the text of the command | Already there | `docs/permissions.md:51` |
| BP10 | Deny or ask before a merge or a publish | Already there | `docs/permissions.md:53`, `S/merge-pr/SKILL.md:31` |
| BP11 | Run commands in the sandbox | Outside | Each user sets it up. Native Windows has [no sandbox](https://code.claude.com/docs/en/sandboxing) |
| BP12 | Run long sessions in the cloud | Outside | Each user sets it up |
| BP13 | Write acceptance tests before the code | Already there | `S/feature-pipeline/stages/spec.md:49` and `:77` |
| BP14 | Deny edits of the acceptance tests | No change | A plugin cannot ship a permission rule. The text bans a weaker test in `S/engineering-discipline/SKILL.md:29` |
| BP15 | Prefer tests that are harder to fool | Already there | `S/engineering-discipline/SKILL.md:77`, `S/subagent-orchestration/SKILL.md:97` |
| BP16 | Run the real program after a change | Already there | `S/subagent-orchestration/SKILL.md:95` |
| BP17 | Keep a `verify` skill in each repository | Outside | The bundled `/verify` works with no setup |
| BP18 | Hold one check script for the hook and for CI | Outside | `S/review-loop/SKILL.md:144` reads the commands from the instructions file |
| BP19 | Run the checks in a Stop hook | No change | A hook in a plugin runs in every project of the user. The check script belongs to the project |
| BP20 | Require a pull request and the CI job by name | Outside | A setting of each repository |
| BP21 | Put no condition on a required job | Outside | A setting of each repository |
| BP22 | Name owners of the files that decide what passes | No change | `S/review-loop/SKILL.md:146` reads the rule files at the base commit, so a change cannot edit its own judge |
| BP23 | Keep deploy keys in a GitHub environment | Outside | A setting of each repository |
| BP24 | Let a fresh agent review, and test each finding | Already there | `S/review-loop/SKILL.md:128` to `:132` |
| BP25 | Limit minor findings and the rounds of review | Already there | `S/review-loop/SKILL.md:37` and `:108` |
| BP26 | Write a `REVIEW.md` | No change | See [REVIEW.md](#reviewmd) |
| BP27 | Choose the depth of review by risk | No change | `S/review-loop/SKILL.md:56` keeps the strongest reviewer for a critical change. The options `--rounds` and `--reviewer` set the depth |
| BP28 | Turn problems of merged pull requests into tests or lint rules | Outside | A useful prompt for a repository with many reviews |
| BP29 | Let a bot watch the pull request | No change | `process-pr-comments` and `merge-pr` do this, and the user approves the gates |
| BP30 | One agent finds, one fixes, fixed rules allow the merge | Already there | `S/review-loop/SKILL.md:89` and `:124`, `S/merge-pr/SKILL.md:31` to `:37` |
| BP31 | Start at most three sessions at a time, never two on the same files | No change | `S/implement-batch/SKILL.md:58` keeps writers apart. The article gives no measurement for the number three |
| BP32 | Cloud project threads load no deny rules and no hooks | Outside | A fact for a user of cloud projects |
| BP33 | Start sessions from a schedule or an event | Outside | The client has this function |

## Notes on three points

### Deny rules for lost work

The [permissions guide](https://github.com/Vasar007/vasar-plugins-marketplace/blob/main/docs/permissions.md) covers force pushes, skipped Git hooks and merges. It does not cover commands that throw away uncommitted work, such as `git reset --hard`.
That is on purpose, because `S/git-sync/SKILL.md:58` uses this command to repair a branch. The first hard stop of `work-modes` covers lost work in text (`S/work-modes/SKILL.md:40`).

### REVIEW.md

[Code Review](https://code.claude.com/docs/en/code-review) and the local `/code-review` read this file. `S/feature-pipeline/stages/review.md:38` reads it too.
`review-loop` does not name it, because in a test the reviewer read the file with no instruction. We change this if a real review misses the file.

### Auto mode and the bypass mode

The classifier of auto mode does not review the calls in `bypassPermissions` mode. The [docs](https://code.claude.com/docs/en/permission-modes) say that most calls run unreviewed there. So a user of the bypass mode depends on deny rules, hooks and the server.

## Outside the marketplace

These points help a person who sets up a repository:

- Read the review comments of the last merged pull requests. Turn a problem that returns into a test or a lint rule.
- Require the CI job by name, and put no condition on it.
- Deny reads of files with keys and passwords. A script can still read them, so the rule stops only mistakes.

## Limits

The article describes Claude Code only. The marketplace also supports Codex, so a skill cannot depend on one setting of one client. We ran none of the example setups. We did not read the study with the testers, and we did not watch the videos.
