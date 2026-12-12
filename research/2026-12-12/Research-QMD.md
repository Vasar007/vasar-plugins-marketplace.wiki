# Research on QMD and evidence in local search

Tobi Lutke published [QMD 2.9.0](https://github.com/tobi/qmd/blob/335195b753096a232a6a0171ec9c1e11f0d51719/package.json) for local Markdown search. I read commit `335195b753096a232a6a0171ec9c1e11f0d51719` of December 5 on December 12, 2026.
The [skill](https://github.com/tobi/qmd/blob/335195b753096a232a6a0171ec9c1e11f0d51719/skills/qmd/SKILL.md) reports 2.3.0 in its own metadata.
The [MIT license](https://github.com/tobi/qmd/blob/335195b753096a232a6a0171ec9c1e11f0d51719/LICENSE) permits reuse. Keep the copyright and permission notice in copies or substantial portions.

The [Claude Code catalog](https://github.com/tobi/qmd/blob/335195b753096a232a6a0171ec9c1e11f0d51719/.claude-plugin/marketplace.json#L7-L26) declares two skills and a local Model Context Protocol (MCP) server.
`qmd` searches and reads Markdown. The `release` skill prepares releases for QMD. Its steps include a Git hook install.
The catalog runs `qmd mcp`. The skill also describes direct shell access.
I found no Codex package in this tree. A Codex trial needs a separate test of the skill and the command or server.
The package requires Node.js 22 or later. It lists native SQLite packages and `node-llama-cpp`.
The `prepare` step can replace the pre-push hook in its clone. See `package.json:29-30` and `scripts/install-hooks.mjs:9-18`.

## What was useful

The skill separates a search result from its source. The [reader](https://github.com/tobi/qmd/blob/335195b753096a232a6a0171ec9c1e11f0d51719/src/cli/qmd.ts#L1344-L1432) can return numbered lines around a hit.
A test can ask for the current rule, then score the cited lines as well as the answer.

The [metadata filter](https://github.com/tobi/qmd/blob/335195b753096a232a6a0171ec9c1e11f0d51719/src/metadata-filter.ts#L479-L507) exposes a trap.
A negative comparison can lose a document with no value for that key.
Give the only current answer no status. Mark an older answer as retired.
Compare the usual results, a visible status label and a filter. Count missing answers as well as old ones.

## What was not useful

The second skill handles releases. A search trial needs no release actions.
The [model loader](https://github.com/tobi/qmd/blob/335195b753096a232a6a0171ec9c1e11f0d51719/src/llm.ts#L287-L298) and [remote provider choices](https://github.com/tobi/qmd/blob/335195b753096a232a6a0171ec9c1e11f0d51719/README.md#L630-L666) add separate dependencies.
A keyword trial can measure the effect of the skill before a trial with models.

## State of the candidate

Include the missing field in the proposed test of retired rules.
No client ran. The gain, actual data transfers and cost remain unknown.
