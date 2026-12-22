# Rethinking Claude Code best practices

[Lydia Hallie, claude.dev](https://claude.dev/blog/rethinking-claude-code-best-practices/), December 16, 2026. Read on December 21 and 22, 2026.

The article moves the best practices from the prompt to the setup. A person no longer steers, approves and tests each step. So the model, the tool or the environment has to do it. One question decides which rule needs a program: if Claude gets it wrong once, can you take it back?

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
- Limit the minor findings of a reviewer. One pull request of the team went through more than fifty rounds of review and fixes in one night.
- Project threads in the cloud do not load the deny rules and hooks of the repository. CI has to catch the rest.

The article also reports a study with 1,053 paid testers. About 14 percent of them noticed a planted dangerous command. Auto mode blocked 89 percent of the same commands. The article says that this does not show how often such a command occurs in normal work.

## Decision for each point

| Point | Verdict | Result in the marketplace |
| --- | --- | --- |
| Remove step lists and old fixes | Changed | [PR 509](https://github.com/Vasar007/vasar-plugins-marketplace/pull/509) cut the Markdown text of the changed files by 37 percent. |
| Let a program hold a fixed rule | Changed | [PR 514](https://github.com/Vasar007/vasar-plugins-marketplace/pull/514) moved four checks into scripts and CI. See [the run report](https://github.com/Vasar007/vasar-plugins-marketplace/wiki/Research-Run-Report#scripts-in-place-of-text). |
| Capitals | No change | The skill, command and agent files held 19 such words before the run and 14 after it. |
| Fresh reviewer and a limit on rounds | Already there | `review-loop` stops after two rounds by default and defers minor findings. |
| Tests that can fail | Already there | `engineering-discipline` asks you to see each new test fail once. |
| Deny rules | Already there | The [permissions guide](https://github.com/Vasar007/vasar-plugins-marketplace/blob/main/docs/permissions.md) gives rules that you can add to your own settings. |
| Stop hook with a check script | No change | A hook in a plugin runs in every project of the user. The check script belongs to the project. |
| Sandbox and cloud environment | No change | Each user sets these up. A skill cannot do it for them. |

## Limits

The article describes Claude Code only. The marketplace also supports Codex, so a skill cannot depend on one setting of one client. We ran none of the example setups. The videos of the article were not watched.
