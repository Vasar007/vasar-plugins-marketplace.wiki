# Research on Mem0 and repeated search results

The December 12, 2026 study compared the [Mem0 source](https://github.com/mem0ai/mem0/tree/50d6f4435b39a94fcc410fc25b45e237849d3bc5) with a local search over Markdown.
The source commit dates from December 8. Its [license](https://github.com/mem0ai/mem0/blob/50d6f4435b39a94fcc410fc25b45e237849d3bc5/LICENSE#L89-L120) is Apache 2.0.
The Python package says 2.2.1. Both client packages say 0.3.3.

## Summary

- [Source](#source) distinguishes the two plugins from the Python library.
- [Point table](#point-table) lists the methods and limits.
- [Candidate](#candidate) describes a test for repeated descriptions (state on 2026-12-24: it ran, no change).
- [Corrections of December 24, 2026](#corrections-of-december-24-2026): the result of the test.
- [Not confirmed](#not-confirmed) lists the open questions.

## Source

The official [Claude Code](https://github.com/mem0ai/mem0/tree/50d6f4435b39a94fcc410fc25b45e237849d3bc5/integrations/claude-code-plugin) and [Codex](https://github.com/mem0ai/mem0/tree/50d6f4435b39a94fcc410fc25b45e237849d3bc5/integrations/codex-plugin) bundles include six skills each.
They cover search, a request to remember something, status, pause, resume and deletion.
The request to remember a fact restates it for later capture. It gives no proof of storage.
Both bundles use Python hooks and a tool server. Claude Code also includes a coding agent.

The two clients share the same [search code](https://github.com/mem0ai/mem0/blob/50d6f4435b39a94fcc410fc25b45e237849d3bc5/integrations/agent-plugin-core/python/memory_core.py#L2274-L2356).
The [first prompt](https://github.com/mem0ai/mem0/blob/50d6f4435b39a94fcc410fc25b45e237849d3bc5/integrations/agent-plugin-core/python/hook_runner.py#L62-L92) can trigger a search.
The [capture path](https://github.com/mem0ai/mem0/blob/50d6f4435b39a94fcc410fc25b45e237849d3bc5/integrations/agent-plugin-core/python/memory_core.py#L1657-L1705) can send messages, changed paths and commands to the Mem0 Platform.
The plugins require review of key storage, background work and [telemetry](https://github.com/mem0ai/mem0/blob/50d6f4435b39a94fcc410fc25b45e237849d3bc5/integrations/agent-plugin-core/python/telemetry.py#L95-L122).
The separate [Python library](https://github.com/mem0ai/mem0/blob/50d6f4435b39a94fcc410fc25b45e237849d3bc5/mem0/memory/main.py#L927-L1026) can extract facts from messages with a model.

## Point table

| Method | Finding |
| --- | --- |
| Narrow the search by project. | A folder filter already handles project scope in a local search. |
| Search on the first prompt. | The prompt can leave the machine. |
| Hide previously shown records for tracked requests. | The [tests](https://github.com/mem0ai/mem0/blob/50d6f4435b39a94fcc410fc25b45e237849d3bc5/integrations/claude-code-plugin/tests/test_memory_core.py#L2475-L2529) distinguish manual searches. A file can change between requests. |
| [Remove repeated lines](https://github.com/mem0ai/mem0/blob/50d6f4435b39a94fcc410fc25b45e237849d3bc5/integrations/agent-plugin-core/python/memory_core.py#L2474-L2498) in combined text. | Test a narrower rule in one result. (state on 2026-12-24: tested, no change) |
| Cut long entries to fit a character limit. | The missing text can change the answer. |
| Capture session evidence. | A changed path alone cannot prove a claim. |
| Look up earlier facts before extraction. | Searching before writing can already find related notes. |
| Compare hashes of extracted text. | This finds exact repeats among the records in view. Paraphrases need separate review. |
| Request current facts. | [Dream](https://github.com/mem0ai/mem0/blob/50d6f4435b39a94fcc410fc25b45e237849d3bc5/docs/platform/features/dream.mdx#L60) describes replacement on the Platform. Local behavior needs separate proof. |
| Pause capture. | The [pause skill](https://github.com/mem0ai/mem0/blob/50d6f4435b39a94fcc410fc25b45e237849d3bc5/integrations/codex-plugin/skills/pause/SKILL.md) warns about queued work and telemetry. |
| Keep history and combine search scores. | The Python library adds model and storage dependencies. |

## Candidate

A search can print one description in both an index and a ranked list.
In a trial, omit the index description only for an exact match of path, title and description in that reply.
Keep all extra search terms. Keep both versions on any difference.
Compare blind answers, citations, extra reads, elapsed time and total context with the original output.
The trial needs no new skill. A direct installation needs a separate test on each client with synthetic data and blocked network access.

## Not confirmed

The study covered both skill sets, their hook maps, selected code and tests.
It did not run the clients, test the hosted service or measure savings.
It found no evidence from this comparison to decide on installation.

## Corrections of December 24, 2026

- The candidate: the page shows its test as open. A local test on 20 notes and 16 queries ran after the review. Without seven duplicate descriptions, the output was about 1.3 percent shorter, and the ranks stayed the same. So the search keeps its output. No test measured the accuracy of answers. See [[Research-Run-Report]], section Search results in the current knowledge base.
