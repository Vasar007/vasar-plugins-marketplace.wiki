# How Gas Town finds work that stopped

[Steve Yegge and contributors](https://github.com/gastownhall/gastown/tree/94cc82289d2ead275a62e1db4ef1d4ada4a1f98e), November 12, 2026, CLI 1.2.1. Read on December 12, 2026. The MIT license requires the 2025 Steve Yegge copyright and permission notice in copies or substantial portions.

## What was useful

[Launch](https://github.com/gastownhall/gastown/blob/94cc82289d2ead275a62e1db4ef1d4ada4a1f98e/internal/cmd/convoy_launch.go#L74-L85) separates preparation from dispatch. A second launch of an open batch fails.
An empty queue can mean that work is blocked. List the unfinished tasks before declaring success.

## What did not fit

A service that automatically starts workers needs separate ownership and storage.
The source lists Claude Code and Codex runtimes. Full operation on Windows also needs a Linux environment for tmux.

## Decision

Keep the current task order and both reviews. A new task service has no demonstrated benefit.
No paid evaluation ran.
