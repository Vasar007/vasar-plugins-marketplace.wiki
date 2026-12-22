# Getting the most out of Opus 5.6

[Addy Osmani, claude.dev](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/), December 21, 2026.
Read together with the [prompting guide](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6) and [migration guide](https://platform.claude.com/docs/en/models/opus-5-6/migration-guide) of Anthropic. Read on December 21 and 22, 2026.

Opus 5.6 needs a goal and a way to test the result more than it needs a list of steps. It also runs more checks by default and follows old style rules literally. The marketplace shortened its workflow skills after this read.

## What was useful

- Give the full problem, a score or a failing test, and leave the way open. In the article, the model found its own method for a chess engine in every run.
- Say how much testing you want. The article suggests one run of the tests for the change and one full run at the end.
- Limit the rounds of review, for example to two. Use a fresh subagent for the critique.
- Treat the warning of another agent as a claim to test. Opus 5.6 can stop because another agent objects without a good reason.
- Start at `medium` effort and test again. The levels do not map from one model to the next.
- Remove old writing rules such as "sacrifice grammar". Keep the rest of the file.

The migration guide adds a fact that the article does not state. Text between tool calls that is longer than a sentence or two counts as a [progress update](https://platform.claude.com/docs/en/models/opus-5-6/migration-guide#show-thinking-text-or-progress-updates). The API leaves it empty by default or returns a summary. So a user can miss the exact words that an agent writes in the middle of a turn.

## The prompt audit

`/doctor prompt-audit` compares your `CLAUDE.md` and skills with the model that runs it. It proposes edits and changes nothing before your answer. The [commands page](https://code.claude.com/docs/en/commands) says that it needs Claude Code 2.1.283 or later. The Claude Code team [announced an update](https://x.com/ClaudeDevs/status/2135116572239057194) of it for Opus 5.6 and Sonnet 5.6.

The guide behind the audit ships with Claude Code. In version 2.1.354, it tells you to remove a controlled language, such as Simplified Technical English, as a rule for all writing. It says that the writing gets stiffer. The [public copy](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/claude-api/shared/prompt-audit.md) of December 4 does not have that row yet. We tested the claim in [[Research-Plain-English-Rules-Comparison]].

## Early user reports

Theo Browne posted three short lists on the release day. None of them gives a measurement.

- [Observations](https://x.com/theo/status/2135111257858650139): strong performance fixes and a better sense of time. The model also took more risks and stopped the wrong development server. Its sentences improved after the author deleted a rule on simplified technical English.
- [Advice](https://x.com/theo/status/2135112875991805995): delete your `CLAUDE.md` files when you switch.
- [Weaknesses](https://x.com/theo/status/2135116259197145310): faces, marketing copy and conversation.

## Decision for each point

| Point | Verdict | Result in the marketplace |
| --- | --- | --- |
| State the goal and leave out the steps | Changed | [Release 9.2.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v9.2.0) has short versions of six skills. The stages, gates, options and report forms stay. |
| Limit repeated tests | Changed | A workflow runs the full tests once before a commit. A subagent runs only the tests for its files. |
| Text between tool calls | Changed | `review-loop` writes its triage as one line. Since [release 9.2.1](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v9.2.1), the question of a gate holds everything that the answer approves. |
| More risk with destructive commands | Changed | [Release 9.1.1](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v9.1.1) removed conflicting texts on deletions and pushes. [Release 9.3.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v9.3.0) tests the merged head before it removes a worktree. |
| Fresh reviewer and a limit on rounds | Already there | `review-loop` uses separate reviewers and stops after two rounds by default. |
| Do not obey other agents blindly | Already there | A fix needs a primary source. The fixer can reject a finding of the reviewer. |
| Start at `medium` effort | Open | The skills keep `high` for reviewers and `medium` for fixers. No run compared the levels. |
| Delete `CLAUDE.md` | No change | Such a file can hold approval and safety rules. Remove single lines and keep those rules. |
| API settings | No change | The plugins send no API requests of their own. |

## Limits

The demos of the article are from Anthropic, and we repeated none of them. We did not watch the videos. For our own numbers, see [[Research-Short-Workflow-Skills]].
