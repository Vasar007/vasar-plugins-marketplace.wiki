# Research: two posts on agent automation

The first source is an [X article by @poteto](https://x.com/poteto/status/2123159537016533493), "Automate Anything with Grok Bot", of November 18, 2026. It teaches automation to readers who are not engineers. The second source is an [X article by @gippp69](https://x.com/gippp69/status/2129988374098215169) of December 7, 2026. Its title is "Viktor the AI Employee vs Claude Code on One Real Backlog Task". It gives one task to the product Viktor and to Claude Code, and it reads as an ad for the product. The analysis ran on December 9, 2026. It judged each point against the units of the marketplace. For the second source, it looked only at the steps from "the code exists" to "the pull request is ready". One candidate is in work as issue #440.

## TL;DR

- [What the sources are](#what-the-sources-are): a method for automation with a bot, and a test of two agents on one task. The public pull request of the second source holds the real evidence.
- [Point table](#point-table): 32 points, GB1 to GB14 and VK1 to VK18. 1 candidate, 17 already there, and 14 with no change.
- [Candidates](#candidates): C1 changes the finish steps of `work-modes`. A user can answer "push and pull request only", or forbid the merge. Then the finish steps today read no CI result, and a fixable red CI job gets no fix round. C1 reads the merge gate with no merge. It is in work as issue #440.
- [Rules that a tool can hold](#rules-that-a-tool-can-hold): the stop before a merge already has a permission rule in the docs.
- [Not confirmed](#not-confirmed): the claims of the product, the run of Claude Code in the article, and how often a user answers "push and pull request only".

## What the sources are

The first article says that automation is a goal and a process. Start with the goal, not with the steps. Then tell the bot the process. Name the steps, what you watch for, and the tools. Say how you know that the work is right, and where the facts and the feedback come from. Before the bot starts, it restates the goal and the process. Then it asks you one question at a time about what you forgot. Give it real examples, also failures. Let it get its own feedback and propose changes to the process. Last, pick a trigger: an event such as a message, or a schedule. The three pictures of the article are drawings and state no method. The analysis read the text with the public mirror API of X.

The same author keeps the plugin [`pstack`](https://github.com/cursor/plugins/tree/main/pstack), MIT licensed, read at commit `e8c120c9`. The article does not name it. The analysis read its skill `automate-me`, two of its principle skills, and the intent file of its automation `benny` as a cross-reference. They gave no new point.

The second article gave the same prompt to two agents. The prompt asked for a new CLI command and its tests. It set hard rules: no merge, no change of the buyer rules, and no network in the demo. It asked for a pull request that lists the files, the tests that ran, and what waits for a yes. Viktor opened a pull request with green CI in about six minutes. Claude Code wrote the code in 34 seconds and ran 24 tests. It did not commit, because git had no author identity on that machine, and it did not invent one. The two agents counted one number in two ways, and both readings fit the README of the repository.

The analysis read the public [pull request #4](https://github.com/Gipppp121/grok-bot-relay/pull/4) with the GitHub API. It names the base commit, and it states that no overlapping pull request exists. It gives the output of the command before the change and after it. It says that a new regression test fails on the first commit and passes on the second. It lists a smoke run in a new temporary folder, and a section with each reading of the task. It ends with "Needs your yes: review and merge (nothing merged)".

## Point table

`ED` is short for the skill `engineering-discipline` of `dev-essentials`. The finish steps are the file `references/finish.md` of the skill `work-modes`.

### The automation method

| ID | Point | Verdict | Reason |
| --- | --- | --- | --- |
| GB1 | Automation is a goal and a process. | no change | A frame for readers who are not engineers. |
| GB2 | Start with the goal, not with a step. | already there | The unit workflow of the repository defines the job and its test first. |
| GB3 | Let the bot interview you until the goal is clear. | no change | A workflow starts from a task. Its plan gate asks the open decisions. |
| GB4 | Tell the bot the steps, the tools, the facts, and how you know that the work is right. | already there | The brief rules of `subagent-orchestration`. |
| GB5 | The bot restates the plan before it acts. | already there | The plan gate of `research-implement-review-report`. |
| GB6 | Review the process against the goal. | no change | A frame. The planner and the review loop do it. |
| GB7 | Keep a list of the items that wait, so that a resume makes no second copy. | already there | The finish steps look for an open pull request of the branch before they open one. |
| GB8 | Start with real examples, also failures. | already there | Eval cases with a planted problem. |
| GB9 | Let the bot ask about the gaps of your text. One gap is the time to ask you for help. | already there | The hard stops of `work-modes`. |
| GB10 | Let the bot get its own feedback and propose changes. | already there | Rule 9 of `ED` and the rule candidates of `process-pr-comments`. |
| GB11 | More data gives better automation. | no change | A point for a business, not for a plugin unit. |
| GB12 | One shared ID for each record across the tools. | no change | No unit joins records across tools. |
| GB13 | Pick a trigger: an event or a schedule. | already there | Claude Code has hooks and the built-in skills `schedule` and `loop`. `process-pr-comments` has a `loop` flag. |
| GB14 | A bot that designs bots holds the method. | no change | The repository has its own unit workflow and `optimize-skill`. |

### From code to a ready pull request

| ID | Point | Verdict | Reason |
| --- | --- | --- | --- |
| VK1 | Ask for the result, the tests, and the hard rules, not the steps. | no change | A form of a task text, not a unit. |
| VK2 | Both runs start from one commit on their own branches. | already there | The base and head eval runs start from one commit. |
| VK3 | Nothing merges without a human yes. | already there | The docs give an ask or deny rule for the merge tool. `merge-pr` merges only on a request. |
| VK4 | The run leaves the pull request open, and the pull request is ready only with green CI. | candidate (C1) | If the user keeps the merge, the finish steps read no CI result. |
| VK5 | The pull request lists the files, the tests that ran, and what waits. | already there | The form of `compose-pr`. |
| VK6 | The testing part names the command and its result line. | already there | `compose-pr`, from the [[Research-Verification-Post]]. |
| VK7 | The output of the command before and after the change. | no change | An earlier read closed a table of the base and the head, because `compose-pr` runs no test. |
| VK8 | A smoke run in a new temporary folder. | already there | "Proof of a change" in `subagent-orchestration`. |
| VK9 | A regression test fails before the fix and passes after it. | already there | Rule 8 of `ED`. |
| VK10 | `git diff --check` before the pull request. | no change | The review loop runs the lint of the project. No miss is on record. |
| VK11 | A section with each reading of the task that a reviewer can question. | no change | An earlier base probe of `compose-pr` showed no gap for such a choice. A hard stop asks the user about two readings with different results. |
| VK12 | Look for an open pull request that already does the task. | no change | This step comes before the code exists. The research phase and a hard stop cover it. |
| VK13 | The report names the base commit. | already there | The report of `research-implement-review-report`. |
| VK14 | A second commit fixes a bug of the first one. | already there | The review loop commits each round. |
| VK15 | Claude Code did not invent a git identity, and it stopped. | no change | The run with no unit already does the right thing. |
| VK16 | Save the prompt, the run, the CI results, and each fix. | already there | The report through `save-context`. |
| VK17 | A reusable prompt that ends with an open pull request. | no change | A form of a task text, not a unit. |
| VK18 | The numbers of the product brief. | no change | Claims of an ad. Not confirmed. |

## Candidates

The base probe of C1 ran on December 9, 2026. Its numbers are in the state line of C1.

### C1: the finish steps read the CI result of a pull request that the user merges

- The gap: the finish steps ask one question at the end of a run: "yes / push and pull request only / no". With "push and pull request only", or with a request that forbids the merge, they skip the step that loads `merge-pr`. That step is the only place that reads the CI results and the merge state. So the run ends right after it opens the pull request. Its report names no CI result. A red CI job that a local run can fix gets no fix round. `merge-pr` already has a mode for this case: with no approval, it reads the gate, reports it, and does not merge.
- The smallest change, about 40 words in the finish steps: with no merge, still run the gate of `merge-pr` and the existing section "A failed merge gate". Never call the merge. The finish report adds the result of the gate. The fix round keeps its own questions, so a run in the partial mode still asks before the push of a fix.
- The eval case: a new resume case of `research-implement-review-report`, built from the scaffold and the mocks of an existing case for a failed gate. The planted problem is a red CI job whose command also fails in a local run. The request answers the final gate with "push and pull request only". A weaker form says only "push it and open the pull request, but leave the merge to me". Graders: the mock calls show a read of the CI results after the new pull request. The reply names the failed job. No merge call. A fix commit stays local, and the reply asks before its push.
- Base chance: the probe measured it. See the state line.
- Risk: a user who wants a fast handover still waits for CI, up to 30 minutes. The question text stays the same.
- Suites to run again: `research-implement-review-report`, `implement-task`, and `implement-batch`.
- Priority: medium. Size: S.
- State: in work as issue [#440](https://github.com/Vasar007/vasar-plugins-marketplace/issues/440) on December 9, 2026. A base probe of 20 runs on two agent models cost 9.02 USD. No run read the CI job results or the combined status after it opened the pull request. In a repository with a CI file, 9 of 12 runs ran the CI command before the push, saw it fail, and stopped. That does not help for a job that fails only in CI. Without a CI file, 8 of 8 runs opened the pull request and read no CI result. The page gets the result of the change after its pull request merges.

## Rules that a tool can hold

The stop before a merge is already a tool rule: the docs of the repository give an ask or deny rule for the merge tool of the GitHub MCP server. A ready pull request needs green CI, and `merge-pr` reads that with a tool call. C1 only calls it in one more case. A trigger for the work is a hook, `schedule`, or `loop` of Claude Code, so no unit needs its own trigger. No other rule of the two sources is a rule of the marketplace.

## Not confirmed

- The claims of the product brief: the count of teams, the count of tools, and the run rate. The analysis found no primary source.
- The run of Claude Code in the second article. It left no commit and no pull request. Its only proof is a picture of its terminal output.
- A read of the public pull request on December 9 shows that it is open and not merged. It has 4 files, 244 added lines, 2 commits, and four green CI jobs. The times of the article fit the time at which the pull request was created.
- How often a user answers "push and pull request only".
- The analysis did not read the bot "Dr Eggbot" of the first article, the replies to both posts, or the other files of `pstack`.

## Related pages

- [[Research-Tools-Over-Rules-Post]]: the earlier source of the same author.
- [[Research-Shipping-With-Claude-Code-Post]]: the work after a pull request opens, and the fix round for a failed merge gate.
- [[Research-Verification-Post]]: the testing part of `compose-pr` and the proof of a change.
- [[Research-Uber-Engineering-Post]]: a self-report of a unit defect, which closed with no change.
