# Two posts on model choice: the advisor and Jev

The first source is a [post by thedelost](https://x.com/thedelost/status/2109369295860035641) of October 11, 2026. It has a video of 37 seconds. The second source is an [X article by hanakoxbt](https://x.com/hanakoxbt/status/2101709924828934222) of September 20, 2026.

We read both on December 24, 2026. The [advisor docs](https://code.claude.com/docs/en/advisor) and the [TypeSafe docs](https://docs.typesafe.ai/introduction) were the sources for the comparison.

The first post runs Sonnet as the main session and asks Opus for advice at three moments. Haiku subagents search. A model with the name Jev makes the small decisions. The second post explains Jev.

## What was useful

The advice of the first post is out of date. Anthropic deprecated the advisor in Claude Code. For most subscriptions it turns off on January 5, 2027. The docs now recommend one strong model.

Jev is a real product. TypeSafe AI sells it as an API. It gets a text and a list of allowed answers, and returns one answer with a probability. It writes no text. The SDKs have the MIT license. We found no public weights. TypeSafe says that Jev does not replace the model of a coding agent.

The article is also an advertisement for a paid course. The price that it names is correct. The large factors for speed and cost come from the vendor.

Two independent tests give a more exact picture.

- One [test with 111 cases and 243 calls](https://github.com/ghubnab99/jev-enterprise-decision-fabric/blob/main/docs/evaluations/agent-action-gate-v1.md) compared Jev with Claude Opus 5. Jev was right in 100 of the cases and Claude in 102. Of the calls, Jev got 224 right and Claude 218. Jev was much faster and cheaper.
- [JevBench v1.3.0](https://github.com/fstandhartinger/jevbench/blob/main/RESULTS-v1.2.md) compares many models. Jev is first in the total score, which also counts calibration, speed and cost. For correct decisions alone, a small general model scored higher, at about six times the cost.

## Decision

Line numbers are from commit [`c8005421`](https://github.com/Vasar007/vasar-plugins-marketplace/tree/c8005421). `S/` is `essentials/dev-essentials/skills/`.

| Point | Verdict | Place or reason |
| --- | --- | --- |
| Sonnet with an Opus advisor, and a rule that forces the calls | No change | The advisor is deprecated, and no setting forces a call |
| Haiku subagents for search and docs | Already there | `S/subagent-orchestration/SKILL.md:37` |
| Stronger help for the plan, a repeated error and the final review | Already there | `S/subagent-orchestration/SKILL.md:24` and `:40` |
| Better results with fewer tokens | No change | The post has no measure |
| The prompt that rebuilds the setup | No change | We did not run it |
| Jev for choices, scores, tool screening and model routing | No change | The plugins call no model API. It adds a key and a second provider |
| Details of the API: question types, parallel questions, fresh option lists, confidence limits | No change | Useful for a service, not for a plugin |
| Keep in code what code can decide, with a small input | Already there | `AGENTS.md:46` |
| A hard rule wins over a model | Already there | `S/work-modes/SKILL.md:40` |
| A valid answer can still be wrong | Already there | `S/engineering-discipline/SKILL.md:55` |
| Labeled examples first, and a fixed model version | Already there | `AGENTS.md:44`, `docs/evals.md:18` and `:49` |
| Run a new gate beside the old one first | No change | The paired evals do this job here |
| Examples with a very low cost | No change | Single runs with no measure of quality. One is an advertisement |

## Limits

We called neither the advisor nor Jev, and we repeated no benchmark. We did not buy the course. We did not find a source for two numbers of the article: 78 against 42 percent for better code around the model, and 68 percent agreement.
