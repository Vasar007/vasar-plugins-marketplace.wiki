# Graphiti and changes to a rule

The [Graphiti repository](https://github.com/getzep/graphiti/blob/d34b01a4c3931ee320ced9ac72756075f970d3d1/README.md) from Zep Software describes a graph of facts that can change over time.
This review used commit `d34b01a4c3931ee320ced9ac72756075f970d3d1` of December 11, 2026.
The review took place on December 12, 2026. The [license](https://github.com/getzep/graphiti/blob/d34b01a4c3931ee320ced9ac72756075f970d3d1/LICENSE) is Apache 2.0.

## Summary

- [What the source offers](#what-the-source-offers) explains how a fact can expire.
- [Point table](#point-table) lists the methods and their limits.
- [Candidate](#candidate) proposes a test with a retired rule.
- [What remains open](#what-remains-open) covers client support, costs and risks.

## What the source offers

An episode records an input. An edge states a fact about two entities.
A change can arrive after it takes effect. A search for an earlier date must still find the old fact.
The [core package](https://github.com/getzep/graphiti/blob/d34b01a4c3931ee320ced9ac72756075f970d3d1/pyproject.toml#L1-L23) says `1.0.0rc1`.
The [reference server](https://github.com/getzep/graphiti/blob/d34b01a4c3931ee320ced9ac72756075f970d3d1/mcp_server/pyproject.toml#L1-L14) says `2.0.0`.
Its [lock file](https://github.com/getzep/graphiti/blob/d34b01a4c3931ee320ced9ac72756075f970d3d1/mcp_server/uv.lock#L795-L797) selects core `0.32.0`.
The server uses the Model Context Protocol (MCP) to connect tools to assistants.

## Point table

| Method | Finding |
| --- | --- |
| [Separate the end of a fact from the date of the record](https://github.com/getzep/graphiti/blob/d34b01a4c3931ee320ced9ac72756075f970d3d1/graphiti_core/edges.py#L80-L104). | Test a visible status label. |
| [Search before work and capture new facts](https://github.com/getzep/graphiti/blob/d34b01a4c3931ee320ced9ac72756075f970d3d1/mcp_server/docs/cursor_rules.md#L3-L19). | Search first. Keep a separate decision about what to save. |
| [Match exact facts before a model call](https://github.com/getzep/graphiti/blob/d34b01a4c3931ee320ced9ac72756075f970d3d1/graphiti_core/utils/maintenance/edge_operations.py#L942-L985). | Test a rule that returns after a gap. The comparison omits dates. |
| [Keep distinct source IDs on a duplicate](https://github.com/getzep/graphiti/blob/d34b01a4c3931ee320ced9ac72756075f970d3d1/graphiti_core/utils/maintenance/edge_operations.py#L1101-L1133). | Test the same input twice. |
| [Fill missing source links from the batch](https://github.com/getzep/graphiti/blob/d34b01a4c3931ee320ced9ac72756075f970d3d1/graphiti_core/utils/maintenance/edge_operations.py#L316-L323). | An unrelated source can receive credit. Require the exact passage. |
| [Ask for evidence of a conflict](https://github.com/getzep/graphiti/blob/d34b01a4c3931ee320ced9ac72756075f970d3d1/graphiti_core/prompts/dedupe_edges.py#L77-L85). | A new event can leave the rule intact. |
| [Distinguish plans from deadlines](https://github.com/getzep/graphiti/blob/d34b01a4c3931ee320ced9ac72756075f970d3d1/graphiti_core/utils/maintenance/temporal_edge_utils.py#L14-L71). | The patterns use English. Test other languages separately. |
| [Apply inclusive date bounds](https://github.com/getzep/graphiti/blob/d34b01a4c3931ee320ced9ac72756075f970d3d1/mcp_server/src/utils/type_config.py#L132-L187). | Test a missing end date and the exact moment of change. |
| [Combine text and vector results](https://github.com/getzep/graphiti/blob/d34b01a4c3931ee320ced9ac72756075f970d3d1/graphiti_core/search/search_config_recipes.py#L105-L110). | Measure recall and cost against text search. |
| [Select data by group](https://github.com/getzep/graphiti/blob/d34b01a4c3931ee320ced9ac72756075f970d3d1/SECURITY.md#L11-L24). | The reference server gives callers access across groups. |

## Candidate

The proposed test compares normal results with the same results that mark retired rules.
Keep their rank and supporting text. Skip the label on a mismatch between the file and the index. Ask what applies today and what applied before the change.
Add a late copy of the old rule. Hide the answer key and vary the order.
Count correct decisions, wrong dates, missed sources, elapsed time and context tokens.
If both versions give the right answer at equal cost, the test shows no gain.

## What remains open

The tree contains [Cursor instructions](https://github.com/getzep/graphiti/blob/d34b01a4c3931ee320ced9ac72756075f970d3d1/mcp_server/docs/cursor_rules.md) and a reference server. The review found no packaged skill.
[Claude Code](https://code.claude.com/docs/en/mcp) and [Codex](https://developers.openai.com/codex/mcp/) document local MCP processes.
The [server](https://github.com/getzep/graphiti/blob/d34b01a4c3931ee320ced9ac72756075f970d3d1/mcp_server/src/graphiti_mcp_server.py#L1193-L1226) offers standard streams and HTTP.
Neither client ran in this review.

The [defaults](https://github.com/getzep/graphiti/blob/d34b01a4c3931ee320ced9ac72756075f970d3d1/mcp_server/config/config.yaml#L8-L67) pair a local database with remote models.
The [security policy](https://github.com/getzep/graphiti/blob/d34b01a4c3931ee320ced9ac72756075f970d3d1/SECURITY.md#L3-L24) describes missing access controls.
An isolated comparison needs local models, disabled [telemetry](https://github.com/getzep/graphiti/blob/d34b01a4c3931ee320ced9ac72756075f970d3d1/graphiti_core/telemetry/telemetry.py#L29-L37) and a block on outbound traffic.
Include setup, updates and the cost of the tool descriptions. No trial established a gain or a reason to install.
