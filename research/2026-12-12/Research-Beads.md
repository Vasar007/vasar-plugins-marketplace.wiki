# How Beads separates ready work from ownership

[Beads contributors](https://github.com/gastownhall/beads/tree/3a6b78c257c07bc19d38c363625e4e68083810e5), December 11, 2026, version 1.3.4. Read on December 12, 2026. The MIT license requires the 2025 Beads Contributors copyright and permission notice in copies or substantial portions.

## What was useful

[The claim code](https://github.com/gastownhall/beads/blob/3a6b78c257c07bc19d38c363625e4e68083810e5/internal/storage/issueops/claim.go#L160-L205) compares the version that a worker read with the version in the store.
A retry by the same worker and a competing claim need different results.

## What did not fit

The [task agent](https://github.com/gastownhall/beads/blob/3a6b78c257c07bc19d38c363625e4e68083810e5/plugins/beads/agents/task-agent.md#L9-L16) can report completion for an empty ready list.
Open work can still depend on another task. The current workflow expects a result for each assignment.
Both clients also need the CLI and its store.

## Decision

Keep the current tracker. A task list alone cannot prove who owns a task.
No paid evaluation ran.
