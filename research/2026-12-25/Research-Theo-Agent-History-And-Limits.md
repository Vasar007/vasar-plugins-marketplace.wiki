# A video on usage limits and agent history

The two sources, both read on December 25, 2026:

- [If you have a Claude sub, watch this](https://www.youtube.com/watch?v=vndWIXZtD1A) by Theo (t3.gg), December 24, 2026, 38:41.
- [His X posts](https://x.com/theo/status/2136193752117252340) of the same day, with ten prompts below the first post.

Theo shows how he uses up a doubled usage limit. Behind the jokes there is a method. Keep the history of your agents, search it for slow and failed work, and turn the failures into tests. He leads the product T3 Code, and the video has a sponsor that sells faster CI.

## What was useful

The chain from history to evals is the best part. An eval is a test that runs an agent on a small task and grades the result.

1. Collect the failures that come back in the history of all machines.
2. Rebuild each one in a small test project with the same skills, tools and instructions.
3. Confirm that the case still fails in the same way as in real use.
4. Change the text and the tools until the case passes.
5. At a full score, shorten the text and keep the score.
6. Commit the cases, so that a later change shows a regression.

The repository has a part of this chain. Its rules ask for cases that can fail, for a comparison of two versions and for the same score after a cut. They do not name the history as a source, and they do not ask for the failure of real use. Step 3 is easy to skip. Without it, a case can pass on the old text and prove nothing.

Step 1 needs old history. Claude Code deletes transcripts [after 30 days](https://code.claude.com/docs/en/settings-reference#cleanupperioddays) by default. For a longer period, set `cleanupPeriodDays` in `~/.claude/settings.json`.

## Decision

One change came directly out of it: a faster CI for this repository, in [#549](https://github.com/Vasar007/vasar-plugins-marketplace/pull/549). The method of the video then led to a second change, in two skills. Line numbers are from commit [`c60865a4`](https://github.com/Vasar007/vasar-plugins-marketplace/tree/c60865a4). `S/` is `essentials/dev-essentials/skills/`, and `A/` is `essentials/dev-essentials/agents/`.

| Point | Verdict | Place or reason |
| --- | --- | --- |
| Make slow CI jobs faster and measure the gain | Done | Each job ran its test modules one after the other. Now several modules run at the same time on one machine, so the job names stay. The Windows job went from 602 to 311 seconds, and the Linux job from 443 to 293 |
| Shorten the text at the same score | Already there | `AGENTS.md:46-47` |
| Commit the cases and compare versions | Already there | `docs/evals.md:44-51` |
| Cap the review rounds | Already there | `S/review-loop/SKILL.md:23` |
| Let a second agent challenge each bug report | Already there | `A/bug-verifier.md:11-12` |
| Claim no success without a proof | Already there | `S/engineering-discipline/SKILL.md:55` |
| Take eval cases from repeated failures in the history | Done once | A study of our history gave two cases that fail in the same way as real runs. One sentence in two skills repairs them, in [#553](https://github.com/Vasar007/vasar-plugins-marketplace/pull/553). The rules of the repository stay as they are |
| Run each eval in Claude Code | No change | `AGENTS.md:45` allows one client for behavior that both clients share |
| Try low and medium effort on old tasks | No change yet | We compared `medium`, `high` and `xhigh` for reviews of two scripts only, and kept the levels. On ten short synthetic tasks we compared `low`, `medium` and `high`. `medium` had no miss on either model. Long and vague tasks are not measured |
| Audit a whole repository for useless code | No change | The skills judge new code. One prompt starts such an audit, see also [[Research-Code-Slop-Scanners]] |
| Delete tests that never caught a fault | No change | A useful test can wait years for its fault. Ask for a proof before you delete it |
| Search the history for slow tools and for a lack of CPU or memory | No change | One prompt does it |
| Close old issues and pull requests, one agent for each | No change | One prompt does it. Ask for examples and an approval before the first close |
| Set a bold target, such as 50 percent less | No change | The target belongs to the request of the user |
| Tell an agent that a friend found a tenfold gain | No change | The false statement asks for a result that perhaps does not exist |
| Stop after two empty rounds in a row | No change | Our [[Research-Dynamic-Workflows-Posts]] tested a stop after one empty round. Two rounds are not tested |
| Inbox view of threads, more machines, several subscriptions | No change | Features of a client, or a matter of money |

## Limits

We read the full automatic captions and all posts. We viewed one frame for each 15 to 40 seconds. We ran none of the prompts.

These claims have no proof in the sources:

- A plan for 200 dollars gives use worth 28,000 dollars in a month.
- Codex deletes history after 30 days. Its [reference](https://developers.openai.com/codex/config-reference) names a size limit and no age limit.
- T3 Code uses its own tools better because of such evals. The video shows no score.
- The cleanup of useless code removed 324,384 lines. The pull request says that translation files and generated types are a large part of them.
