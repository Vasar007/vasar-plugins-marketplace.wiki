# Digest of three Google guides on agent design

[Post by alex_prompter](https://x.com/alex_prompter/status/2133476076445896920), December 17, 2026. Read on December 23, 2026, together with its sources: the Google Cloud guides on [components](https://docs.cloud.google.com/architecture/choose-agentic-ai-architecture-components), [design patterns](https://docs.cloud.google.com/architecture/choose-design-pattern-agentic-ai-system) and [multi-agent systems](https://docs.cloud.google.com/architecture/multiagent-ai-system).

The post turns the guides into 20 steps. All 20 match the guides. One rule is stricter than its source: the post wants a person for every critical action, and Google offers this pattern for tasks that need it.

## Decision

Line numbers are from commit [`6eaa32b5`](https://github.com/Vasar007/vasar-plugins-marketplace/tree/6eaa32b5). `S/` is `essentials/dev-essentials/skills/`.

| Steps | Verdict | Place or reason |
| --- | --- | --- |
| 1 to 3: start with one call or one agent | Already there | `S/subagent-orchestration/SKILL.md:42` |
| 4 to 7: small tool sets and a memory store | No change | The plugins ship no tools and no server |
| 8: a model for each job | Already there | `S/subagent-orchestration/SKILL.md:11` |
| 9: say what the agent does not know | Already there | `S/engineering-discipline/SKILL.md:55` |
| 10 and 20: code decides the fixed steps | Already there | `AGENTS.md:46` |
| 11 and 12: a critic with a limit of rounds | Already there | `S/review-loop/SKILL.md:23` and `:37` |
| 13 and 14: a coordinator for varied work, a swarm last | Already there | `S/subagent-orchestration/SKILL.md:71` |
| 15 to 17: approval, least access, untrusted pages | Already there | `S/work-modes/SKILL.md:40`, `S/review-loop/SKILL.md:25` |
| 18 and 19: judge the steps, measure the cost first | Already there | `AGENTS.md:44` to `:47` |

The guides help a person who builds an agent service in the cloud. For the plugins they change nothing.

## Limits

We did not view the diagrams of the guides, and we built none of the patterns.
