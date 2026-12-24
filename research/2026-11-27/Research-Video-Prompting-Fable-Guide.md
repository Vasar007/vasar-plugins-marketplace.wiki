# Research: the video "How to Prompt Claude Fable 5.2"

The source is a video by Rob Shocks of Switch Dimension, published on November 10, 2026: ["How to Prompt Claude Fable 5.2 [Anthropic's Own Guide]"](https://www.youtube.com/watch?v=ha1Iu9YWMtw). A video is a secondary source. So the analysis also read the two Anthropic pages that the video uses: [Prompting Claude Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2) and [What's new in Claude Fable 5.2](https://platform.claude.com/docs/en/models/fable-5-2/whats-new-fable-5-2). The analysis ran in November 2026 and found no new change.

## Summary of the source

The first half of the video is about the choice of a model. Start most work on Opus at its default effort. Move well-scoped work down to Sonnet, and high-volume work and small subagents down to Haiku. If Opus at a high effort falls short, or for a long unattended run, move up to Fable. Change the effort before the model, and switch models at a natural break, because a new model writes the prompt cache again.

The second half gives five prompting changes for Fable 5.2. Describe the outcome, not the steps. Add a block of text that makes the model finish the whole task. Say who owns the code. Keep an eye on subagents and on their models, and remove old lines that tell the model to delegate. Write exact rules and exact approvals, because Fable follows rules as written.

## What was useful

No point became a change. The Anthropic guide confirms most of the prompting points, and the marketplace already follows them or has a measured reason not to:

- The model rules of `subagent-orchestration` already start on Opus at `medium`, and they change the effort before the model. They move to Fable only after a step falls short. The release page gives the same advice.
- Every dispatch names its model, and the code search agent runs on Haiku. So a Fable session does not run its subagents on Fable.
- A run of all trigger and workflow eval cases on Fable gave each case a score of 1.00. The workflows ended no turn early, made the same dispatches as on Opus, and did not hold back routine work. Its cost was 1.4 to 1.8 times the cost on Opus, under the price factor 2.
- The guide says to leave out the ownership sentence where the user owns the code and wants few changes. That is the case of the workflows, and they have no such sentence.

## What was not useful

| Id | Point | Reason |
| --- | --- | --- |
| RP1 | Fable 5.2 is faster and cheaper than Fable 5.1. | Skill text states no price or speed. |
| RP2 | An Anthropic engineer still prefers Opus for everyday work. | Opus is already the default. |
| RP3 | Start on Opus at its default effort. | Already the start of the model ladder. |
| RP4 | Move well-scoped work down to Sonnet. | Already in the model rules. |
| RP5 | Use Haiku for high-volume work and small subagents. | Already in the model rules. |
| RP6 | If Opus at a high effort falls short, move up to Fable. | Already the top of the ladder. |
| RP7 | Change the effort before the model. | Already the rule of the ladder. |
| RP8 | Plan at `medium`, and raise the effort for a long unattended run. | The ladder moves a step to Fable at `high`, which is the start that the guide names. (corrected on December 24, 2026, see below) |
| RP9 | Switch models at a natural break. | A session keeps its model, and other models run in subagents. |
| RP10 | Describe the outcome, not the steps. | Not in the guide. The workflow for new units already removes extra instructions. |
| RP11 | Ask Claude to find and fix everything broken in a project. | An anecdote. `bug-hunt` and `review-loop` already do this job. |
| RP12 | You do not need to tell Fable to run tests. | Not in the guide. The briefs also go to Sonnet and Haiku, whose guides ask for a named test command. |
| RP13 | Add the block that makes Fable finish the whole task. | The workflows already ask only at a hard stop, and no Fable run ended early. |
| RP14 | Keep guardrails for risky actions. | The hard stops of `work-modes` hold in every mode. |
| RP15 | Say who owns the code. | The workflows edit the code of the user, so the guide says to leave the sentence out. |
| RP16 | Know the model of each subagent. | Every dispatch names its model. |
| RP17 | Remove old lines that tell the model to delegate. | The Fable runs made the same dispatches as the Opus runs, so no extra delegation showed. |
| RP18 | Define your own search agent on Haiku. | `code-locator` already runs on Haiku. |
| RP19 | Write a scoped rule instead of a flat "never". | The hard stops are absolute on purpose, and the autonomous cases passed on Fable. |
| RP20 | Say exactly what you approve. | Advice for the person who answers, not for a skill. |
| RP21 | Test a task on two models. | The repository runs its eval suites on each new model. |
| RP22 | Use Fable as the orchestrator with Opus for the build. | A Fable session with subagents on other models already works. |

## What was done

No candidate, so no change was made.

## Not confirmed

- The analysis did not find the speed claim ("up to 30 percent faster") or the plan limits on the release page (RP1).
- The analysis did not find "describe the outcome, not the steps" in the guide or on the release page (RP10).
- The analysis did not find "you do not need to tell it to run tests" there either (RP12).
- The analysis did not find the claim about the model of the built-in Explore agent in the guide (RP18). (state on December 24, 2026: settled by the docs)
- The analysis did not look for the posts of the Anthropic staff that the video quotes (RP2, RP11, RP22).
- The frames of the video were not viewed. No verdict depends on the screen.

## Corrections of December 24, 2026

- RP8: the page said that the ladder moves a step to Fable at `high`. Since release 7.19.0 it starts Fable at `medium`, and then `high` ([pull request 426](https://github.com/Vasar007/vasar-plugins-marketplace/pull/426)), while the guide says to start at `high`. The choice rests on a measure: after Opus `high`, Fable `medium` cost 0.99 USD and 153 s, against 2.61 USD and 1041 s for Opus `xhigh`.
- RP18: the [subagent docs](https://code.claude.com/docs/en/sub-agents) settle the model of the Explore agent. If a session on a subscription runs Fable, Explore runs on Opus. On some cloud platforms it stays on Fable.
