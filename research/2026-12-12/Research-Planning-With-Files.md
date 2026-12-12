# How Planning with Files selects the right task

[Ahmad Adi and contributors](https://github.com/OthmanAdi/planning-with-files/tree/0873f1d4c7d64894ecf8cccf1e62b37af69a689d), December 12, 2026, version 3.32.1. Read on December 12, 2026. The MIT license requires the 2026 Ahmad Adi copyright and permission notice in copies or substantial portions.

## What was useful

[The resolver](https://github.com/OthmanAdi/planning-with-files/blob/0873f1d4c7d64894ecf8cccf1e62b37af69a689d/scripts/resolve-plan-dir.sh#L342-L369) can reject a choice between several plans in one folder.
An explicit but invalid task ID also leaves the caller without a path. Test this with a newer plan for a different task.

## What did not fit

The plan format, repeated context and separate adapters for Claude Code and Codex add upkeep.
The existing continuation prompt can name the file, worktree and branch. No observed failure warrants a second format.

## Decision

Keep one progress file per assigned folder. Test ambiguous recovery before adding more files or hooks.
No paid evaluation ran.
