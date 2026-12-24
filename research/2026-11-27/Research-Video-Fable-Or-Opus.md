# Research: the video "Fable 5.2 or Opus?"

The source is the video ["Fable 5.2 or Opus? When to use each model in Claude Code"](https://www.youtube.com/watch?v=C33hJGt-ySg) of the Claude channel of Anthropic, published on November 11, 2026. The video is a short form of the [Claude blog post on the choice of a model](https://claude.dev/blog/which-claude-model-should-you-build-with/) of November 9, 2026. An earlier analysis already read that post. This analysis ran in November 2026 and found no new change.

## Summary of the source

Most work starts on Opus at medium effort, the daily driver for complex coding. If the result falls short, raise the effort first, because that is a smaller step than a new model. Ambitious, open-ended work where judgment matters goes to Fable, at twice the price of Opus for each token. (corrected on December 24, 2026, see below) Give Fable the goal and the non-negotiables. Well-scoped work goes down to Sonnet, at half the price of Opus. High-volume, cost-sensitive work such as classification goes to Haiku. One job can also run on several models: Fable leads a large migration, and Sonnet subagents do the well-scoped parts. Last, measure each model on your own tasks.

## What was useful

No point became a change. The model rules of `subagent-orchestration` already follow the blog post that the video comes from:

- Opus at `medium` is the default, and the ladder raises the effort before it moves to a larger model.
- Sonnet runs well-scoped work, and Haiku runs mechanical work.
- A step moves up to Fable only after it falls short on Opus. A user who wants Fable for a whole task picks it, and that choice outranks the rules.
- A run of all trigger and workflow eval cases on Fable gave each case a score of 1.00. The Fable sessions handed their subagent work to Opus, Sonnet, and Haiku, as the video describes. The cost was 1.4 to 1.8 times the cost on Opus.

## What was not useful

| Id | Point | Reason |
| --- | --- | --- |
| FO1 | Start most work on Opus at medium effort. | Already the start of the model ladder. |
| FO2 | Raise the effort before you change the model. | Already the rule of the ladder. |
| FO3 | Move ambitious, open-ended work to Fable. | The ladder moves a step to Fable after it falls short on Opus, and the release page of Fable 5.2 gives the same advice. A user can still pick Fable for a whole task. |
| FO4 | Give Fable the goal and the non-negotiables. | The brief rules already ask for the deliverable and the scope guards. |
| FO5 | Fable plans, works, and tests as it goes. | A claim about the model, with no action for a skill. |
| FO6 | Move well-scoped work down to Sonnet. | Already in the model rules. |
| FO7 | Use Haiku for high-volume, cost-sensitive work. | Already in the model rules. The app feature of the video is out of scope. |
| FO8 | Split one job across models. | The plan and execute split already does this, and it works on a Fable session. |
| FO9 | A subagent has its own context and reports back. | The dispatch rules already cover it. |
| FO10 | Measure each model on your own tasks. | The repository runs its eval suites on each new model. |
| FO11 | Availability and usage limits differ for each plan. | A fact of the plans, with no action for a skill. |

## What was done

No candidate, so no change was made.

## Not confirmed

- The analysis did not confirm that a raise of the effort keeps the prompt cache in Claude Code (FO2). The Fable 5.2 prompting guide says that a new effort value can invalidate the cache, unless the per-message effort feature is used. (state on December 24, 2026: settled by the effort docs)
- The analysis did not compare the prices of the video with the pricing page. (state on December 24, 2026: compared)
- The frames of the video were not viewed. No verdict depends on the screen.

## Corrections of December 24, 2026

- Price of Fable: the page said twice the price of Opus for each token. Fable costs twice as much for input and output, but a cache read costs 0.20 USD for a million tokens on both models ([prices](https://platform.claude.com/docs/en/about-claude/pricing)).
- Prices of the video: the same page settles them. Sonnet 5.6 costs 2 and 10 USD for a million input and output tokens, which is half of Opus 5.6.
- Cache after a raise of the effort: the [effort docs](https://platform.claude.com/docs/en/build-with-claude/effort) settle it. A new top-level effort value can invalidate the cache, and a change for one message keeps it. No verdict depends on it.
