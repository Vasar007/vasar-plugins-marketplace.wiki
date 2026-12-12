# Research on Ruflo and task ownership

The [Ruflo repository](https://github.com/ruvnet/ruflo/tree/c509778f9c44eae601d848232682de4aa850a4b1) by ruvnet combines agent coordination with a local task store.
The December 12, 2026 review used the December 11 commit. The CLI reports 3.87.0 and the swarm plugin reports 0.3.8.
The [MIT license](https://github.com/ruvnet/ruflo/blob/c509778f9c44eae601d848232682de4aa850a4b1/LICENSE) requires the copyright and permission notice in copies or substantial extracts.

## What was useful

A transfer has two steps. The [claim handlers](https://github.com/ruvnet/ruflo/blob/c509778f9c44eae601d848232682de4aa850a4b1/v3/@claude-flow/cli/src/mcp-tools/claims-tools.ts#L287-L369) record the request and wait for the intended recipient.
They withdraw the offer to other workers while the transfer is pending.
The [store](https://github.com/ruvnet/ruflo/blob/c509778f9c44eae601d848232682de4aa850a4b1/v3/@claude-flow/cli/src/mcp-tools/locked-json-store.ts#L89-L123) holds a lock from read through save.
A [controller test](https://github.com/ruvnet/ruflo/blob/c509778f9c44eae601d848232682de4aa850a4b1/plugins/ruflo-swarm/tests/controller.test.ts#L74) treats a success message with no change on disk as insufficient proof.

## What did not fit

The [setup skill](https://github.com/ruvnet/ruflo/blob/c509778f9c44eae601d848232682de4aa850a4b1/plugins/ruflo-swarm/skills/swarm-init/SKILL.md#L16) asks agents to coordinate with each other.
The marketplace keeps one coordinator. Batch planners use separate files and writers take turns on one branch.
The [watcher](https://github.com/ruvnet/ruflo/blob/c509778f9c44eae601d848232682de4aa850a4b1/plugins/ruflo-swarm/scripts/swarm-watch.mjs#L18-L43) polls for changes in status.
A status change cannot replace the report for a specific task.

## Decision

Keep the present tools. A direct install adds local state and a CLI dependency.
The [Codex hook file](https://github.com/ruvnet/ruflo/blob/c509778f9c44eae601d848232682de4aa850a4b1/plugins/ruflo-swarm/hooks/codex-hooks.json) leaves out the Claude pane.
There is no measured reason to add an adapter or a new skill.

## Limits

This review covered the swarm plugin and selected code and tests for claims and scheduling.
No installation, live client test or cost comparison took place.
