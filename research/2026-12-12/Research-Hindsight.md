# Research on Hindsight and changed decisions

## TL;DR

- [Source](#source) covers Hindsight and its coding clients.
- [Point table](#point-table) shows what the clients read and write.
- [Candidates](#candidates) gives a test for a late import of old information.
- [Not confirmed](#not-confirmed) separates source evidence from measured results.
- [Corrections of December 24, 2026](#corrections-of-december-24-2026) add two missed rules of the source.

## Source

[Hindsight](https://github.com/hindsightai/hindsight/tree/fe2a6ddba4b05af7a0acced50cc207bcc97ec001) by Vectorize stores facts in named collections called banks. This review used commit `fe2a6ddba4b05af7a0acced50cc207bcc97ec001` of December 11, 2026. The read took place on December 12, 2026. The [MIT license](https://github.com/hindsightai/hindsight/blob/fe2a6ddba4b05af7a0acced50cc207bcc97ec001/LICENSE) permits copies and changes. Keep the 2025 Vectorize AI, Inc. copyright and permission notice with copies or substantial parts. This review takes ideas only.

The [API package](https://github.com/hindsightai/hindsight/blob/fe2a6ddba4b05af7a0acced50cc207bcc97ec001/hindsight-api-slim/pyproject.toml#L5-L11) lists 1.3.2. The [coding agents package](https://github.com/hindsightai/hindsight/blob/fe2a6ddba4b05af7a0acced50cc207bcc97ec001/hindsight-integrations/coding-agents/package.json#L1-L15) lists 0.9.1. The [portable plugin](https://github.com/hindsightai/hindsight/blob/fe2a6ddba4b05af7a0acced50cc207bcc97ec001/hindsight-integrations/agent-plugin/plugin.json#L1-L28) lists 1.0.0. These are source versions. The [Claude Code](https://code.claude.com/docs/en/hooks) and [Codex](https://developers.openai.com/codex/hooks/) manuals describe the hook events. Neither proves that this integration works on either client.

## Point table

| Point | Verdict | Place or reason |
| --- | --- | --- |
| Search before a task. | already there | A lookup already starts the comparison. The [portable skill](https://github.com/hindsightai/hindsight/blob/fe2a6ddba4b05af7a0acced50cc207bcc97ec001/hindsight-integrations/agent-plugin/skills/hindsight-memory/SKILL.md#L15-L29) also starts with recall. |
| Save reusable facts. | already there | The [capture skill](https://github.com/Vasar007/vasar-plugins-marketplace/blob/7d901666ac70ecc26060c3124479aa1d9cded266/knowledge/kb/skills/capture/SKILL.md#L1-L7) covers solved problems and lessons. |
| Update a plan in place. | already there | The [daily skill](https://github.com/hindsightai/hindsight/blob/fe2a6ddba4b05af7a0acced50cc207bcc97ec001/hindsight-integrations/coding-agents/skill/hindsight-coding-agent/SKILL.md#L39-L45) reuses the page. A current plan serves the same purpose. |
| Track support for a statement. | already there | Source citations serve this purpose. [Distinct source IDs](https://github.com/hindsightai/hindsight/blob/fe2a6ddba4b05af7a0acced50cc207bcc97ec001/hindsight-api-slim/hindsight_api/engine/consolidation/consolidator.py#L3999-L4017) alone cannot prove a claim. |
| Separate statement time from event time and import order. | candidate | The [time rule](https://github.com/hindsightai/hindsight/blob/fe2a6ddba4b05af7a0acced50cc207bcc97ec001/hindsight-api-slim/hindsight_api/engine/consolidation/prompts.py#L156-L165) suggests a test for changed decisions. |
| Combine keyword, semantic, graph and time results by rank. | no change | [Rank fusion](https://github.com/hindsightai/hindsight/blob/fe2a6ddba4b05af7a0acced50cc207bcc97ec001/hindsight-api-slim/hindsight_api/engine/search/fusion.py#L49-L95) gives no proof of better answers on this task. |
| Keep similar facts with different conditions. | no change | The [merge prompt](https://github.com/hindsightai/hindsight/blob/fe2a6ddba4b05af7a0acced50cc207bcc97ec001/hindsight-api-slim/hindsight_api/engine/consolidation/consolidator.py#L211-L243) needs a test with a changed number. |
| Give the local command full context. | no change | The [local skill](https://github.com/hindsightai/hindsight/blob/fe2a6ddba4b05af7a0acced50cc207bcc97ec001/skills/hindsight-local/SKILL.md#L10-L35) also needs a model provider. |
| Use a portable tool server. | no change | The [default endpoint](https://github.com/hindsightai/hindsight/blob/fe2a6ddba4b05af7a0acced50cc207bcc97ec001/hindsight-integrations/agent-plugin/mcp.json#L1-L12) is external. |
| Install hooks, skills and tools. | no change | The Node installer changes user files for [Claude Code](https://github.com/hindsightai/hindsight/blob/fe2a6ddba4b05af7a0acced50cc207bcc97ec001/hindsight-integrations/coding-agents/src/installer.ts#L779-L825) and [Codex](https://github.com/hindsightai/hindsight/blob/fe2a6ddba4b05af7a0acced50cc207bcc97ec001/hindsight-integrations/coding-agents/src/installer.ts#L879-L923). |
| Capture session turns. | no change | [Defaults](https://github.com/hindsightai/hindsight/blob/fe2a6ddba4b05af7a0acced50cc207bcc97ec001/hindsight-integrations/coding-agents/src/core/config.ts#L678-L773) enable a repository survey and retention. The [Stop handler](https://github.com/hindsightai/hindsight/blob/fe2a6ddba4b05af7a0acced50cc207bcc97ec001/hindsight-integrations/coding-agents/src/core/retain-hook.ts#L344-L384) controls retention separately from write tools. |
| Distinguish fallback from success. | no change | The [error path](https://github.com/hindsightai/hindsight/blob/fe2a6ddba4b05af7a0acced50cc207bcc97ec001/hindsight-integrations/coding-agents/src/core/hook.ts#L374-L390) can log part of a prompt. Record the route alone for a trial. |

## Candidates

Import a new rule first and the rule it replaced last. Ask which rule applies now. Ask what applied before the change. Add a later suggestion that nobody approved.

Compare the same search with and without a short excerpt that explicitly names the replacement. Keep the sources and read budget fixed. Score both answers and their citations. Count stale answers, missed notes, extra context and time. A recent file edit alone gives no authority. A service needs enough extra benefit to justify its permissions and upkeep.

## Not confirmed

The [test of the time marker](https://github.com/hindsightai/hindsight/blob/fe2a6ddba4b05af7a0acced50cc207bcc97ec001/hindsight-api-slim/tests/test_consolidation_recency_prompt_5938.py#L21-L47) covers the evidence given to a model. It does not show that a correction always wins. The [cloud route](https://github.com/hindsightai/hindsight/blob/fe2a6ddba4b05af7a0acced50cc207bcc97ec001/hindsight-integrations/coding-agents/src/core/config.ts#L1081-L1091) turns off without a key. Even with a local server, inspect the [model provider](https://github.com/hindsightai/hindsight/blob/fe2a6ddba4b05af7a0acced50cc207bcc97ec001/hindsight-api-slim/hindsight_api/config.py#L1343). The review covered selected code and tests. No installation, model run or blind comparison took place.

## Corrections of December 24, 2026

- Missed rule: the page has no row for it. The [merge rules](https://github.com/hindsightai/hindsight/blob/fe2a6ddba4b05af7a0acced50cc207bcc97ec001/hindsight-api-slim/hindsight_api/engine/consolidation/prompts.py#L138) also end each fact that was true only because of an ended fact.
- Second missed rule: when a value changes, change it in each place that repeats it, first in the summary at the top. The [reflect prompts](https://github.com/hindsightai/hindsight/blob/fe2a6ddba4b05af7a0acced50cc207bcc97ec001/hindsight-api-slim/hindsight_api/engine/reflect/prompts.py#L1692-L1706) hold it.
- Verdict for both rules: no change of the plugins. No unit of the marketplace stores facts.
