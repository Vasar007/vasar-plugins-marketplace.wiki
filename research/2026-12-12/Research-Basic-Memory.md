# Research on Basic Memory and repeated decisions

Basic Machines publishes [Basic Memory](https://github.com/basicmachines-co/basic-memory/blob/fd6100daa6d76d25c56e0606976865e57995014c/README.md) for connected Markdown notes.
I read commit `fd6100daa6d76d25c56e0606976865e57995014c` of December 12, 2026 on that date.
The [Python package](https://github.com/basicmachines-co/basic-memory/blob/fd6100daa6d76d25c56e0606976865e57995014c/pyproject.toml#L1-L11) uses a dynamic version and requires Python 3.12 or later.
Both the [Claude Code](https://github.com/basicmachines-co/basic-memory/blob/fd6100daa6d76d25c56e0606976865e57995014c/plugins/claude-code/.claude-plugin/plugin.json) and [Codex](https://github.com/basicmachines-co/basic-memory/blob/fd6100daa6d76d25c56e0606976865e57995014c/plugins/codex/.codex-plugin/plugin.json) manifests say 1.1.0.

The [root license](https://github.com/basicmachines-co/basic-memory/blob/fd6100daa6d76d25c56e0606976865e57995014c/LICENSE) and package specify the GNU Affero GPL, version 3 or later in the package.
The [skill guide](https://github.com/basicmachines-co/basic-memory/blob/fd6100daa6d76d25c56e0606976865e57995014c/skills/README.md#L179-L181) and Codex manifest say MIT. I found no separate license file in those skill or plugin folders.
Treat a copy into an MIT package as unresolved. Keep the methods in new words.
Sections 4, 5 and 13 cover notices, license terms for modified copies and the source offer for remote users of a modified program.

## What was useful

The [capture skill](https://github.com/basicmachines-co/basic-memory/blob/fd6100daa6d76d25c56e0606976865e57995014c/skills/memory-capture/SKILL.md#L39-L71) looks up a thread before it writes again.
It passes a checksum, a value that identifies the version it read. A [test](https://github.com/basicmachines-co/basic-memory/blob/fd6100daa6d76d25c56e0606976865e57995014c/tests/mcp/test_tool_bm_write.py#L255-L281) covers a mismatch and a missing note.
A useful trial introduces a second writer between read and save. Score whether both contributions survive.

The [cleanup skill](https://github.com/basicmachines-co/basic-memory/blob/fd6100daa6d76d25c56e0606976865e57995014c/skills/memory-defrag/SKILL.md#L66-L82) asks for evidence that one decision replaced another.
Import an old decision last. Ask what applies today and what applied before the change.

## What was not useful

One thread can hold two unrelated fixes. A single fix can span several threads.
A thread identifier alone cannot decide which facts belong together.
The [Codex hook](https://github.com/basicmachines-co/basic-memory/blob/fd6100daa6d76d25c56e0606976865e57995014c/plugins/codex/hooks/pre_compact.py#L1-L22) and [Claude Code hook](https://github.com/basicmachines-co/basic-memory/blob/fd6100daa6d76d25c56e0606976865e57995014c/plugins/claude-code/hooks/pre_compact.py#L1-L15) also select dependencies in different ways.

## State of the candidate

Use the date as a control in the test of changed decisions.
A comparison of the two clients needs separate profiles, matched dependencies and an isolated copy of test notes.
No run measured accuracy, data transfers or upkeep.
