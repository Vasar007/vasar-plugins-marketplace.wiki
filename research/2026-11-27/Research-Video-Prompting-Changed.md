# Research: the video "Claude Just Changed Prompting Forever"

The source is the video ["Claude Just Changed Prompting Forever (You Need To Do THIS)"](https://www.youtube.com/watch?v=dfi3BsEPxic) by Simon Scrapes, published on September 10, 2026. The analysis ran in November 2026 and judged each point of the video against the skills and agents of the marketplace. An earlier research round in October 2026 already read this video, and its changes shipped. So this analysis found no new change.

## Summary of the source

The video says that three old habits now make the output worse on the newest Claude models: spelled-out steps, a lack of context, and orders to check the work again. It fixes a sample prompt live. The new prompt gives the reason for the task, the reader of the result, and what done looks like. It leaves the steps to the model. For a large build, the video lets Claude interview the user and write the brief. It then removes old lines: shouted words such as CRITICAL and MUST, "think carefully", "walk me through your reasoning", and "double-check every number". It tells the user to state the boundary between a question and a request for a change. It puts the writing voice in one place. Last, it says that each skill written before the new models needs a rewrite.

## What was useful

No point became a change. Each point that a skill can act on is already in the marketplace, mostly from the October 2026 round:

- Shouted words were removed from the skill text. The words that are left are in code samples and in "before" examples.
- Blanket orders to check the own work again were removed. A planned reviewer that did not write the work stays, because no source speaks against it.
- A unit test keeps the phrases that ask the model to write out its reasoning out of the plugin files. Such a phrase can make the model refuse.
- The eval case of `optimize-skill` plants a MUST line and a "double-check your work" line, and its graders read the audit for both.
- Each new unit goes through a run with the unit and a run without it, and the extra instructions go.

## What was not useful

| Id | Point | Reason |
| --- | --- | --- |
| SP1 | Give the full task up front, and remove step lists. | The workflow for new units removes each instruction that a run without the unit already follows. |
| SP2 | Use a low effort for a small task. | The model rules of `subagent-orchestration` already allow `low` for mechanical work, and the ladder starts at `medium`. (corrected on December 24, 2026, see below) |
| SP3 | Give the reason behind the request. | The brief rules already paste the context of the session word for word. No run shows a subagent that failed for a missing reason. |
| SP4 | Say what done looks like, and limit the scope. | The brief rules already ask for the deliverable and for scope guards. |
| SP5 | Let Claude interview the user for a large build. | If a material fact is missing, `implement-task` already asks with the question tool. (corrected on December 24, 2026, see below) |
| SP6 | Replace CRITICAL and MUST with plain words. | Already done in the October 2026 round. |
| SP7 | Remove "never use bullets" lines. | No unit has such a rule. |
| SP8 | Rewrite each skill that is older than the new model. | `optimize-skill` is the rewrite tool, and the repository rule runs the main eval suites again on a new model. |
| SP9 | Remove "think carefully". | No unit has such a line. |
| SP10 | Remove "walk me through your reasoning". | A unit test keeps such phrases out. |
| SP11 | Remove "double-check every number". | No unit has such a line. |
| SP12 | A question gets an assessment, not a change. | The units start on a request to act. The rule belongs in a personal instructions file, and no unit edits such a file. (corrected on December 24, 2026, see below) |
| SP13 | Scheduled tasks act alone on reversible steps. | No unit runs as a scheduled task. |
| SP14 | Put the writing voice in one place. | Each unit writes its text by the `simple-english` skill. (corrected on December 24, 2026, see below) |
| SP15 | The OpenAI guide for its new model agrees. | Out of scope for a Claude Code marketplace. (corrected on December 24, 2026, see below) |
| SP16 | Humanizer skills become redundant. | The style skills of the marketplace give rules for form, not a list of banned words. |
| SP17 | The colleague test: a reader with no context understands the prompt. | The brief rules already ask for a self-contained brief. |
| SP18 | Anthropic cut most of the Claude Code system prompt. | A fact with no action for a unit. |
| SP19 | Set the length of the deliverable. | The run format already puts long results in files and asks for one short status line for each phase. |

## What was done

No candidate, so no change was made.

## Not confirmed

- The analysis did not find a source for the claim that scheduled tasks get the opposite paragraph in their system prompt (SP13).
- The analysis did not read the OpenAI guide (SP15).
- The analysis found only the figure of the cut of the Claude Code system prompt, not how the cut was made (SP18).
- The frames of the video were not viewed. No verdict depends on the screen.

## Corrections of December 24, 2026

- SP2: the page said that the model rules allow `low` for mechanical work. These rules give mechanical work to Haiku, and the ladder starts at `medium`. A skill or the user can name `low`.
- SP5: release 7.29.0 added `decision-interview`, which interviews the user on the open decisions of a plan. If the task is unclear, `implement-task` asks.
- SP12: the page said that no unit edits a personal instructions file. `promote-conventions` edits the global `CLAUDE.md` with `--update-global-claude-md`, also before this analysis. The units start on a request to act, and the marketplace does not write the rules of a user.
- SP14: the page said that each unit writes its text by the `simple-english` skill. The style rules are in that outside skill, and only `bug-hunt` and `optimize-skill` load it. Each of the two has a fallback.
- SP15: the page said that the guide is out of scope. The marketplace supports Codex since release 7.31.0, so the guide is in scope now. Nobody read it for this page.
