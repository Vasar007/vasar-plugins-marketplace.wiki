# Research on Oh My ClaudeCode

[Yeachan Heo and contributors](https://github.com/Yeachan-Heo/oh-my-claudecode/tree/a1ae209c28689111e35f71886a04f4ebf61d3188) publish this Claude Code plugin under the MIT license.
This review of December 12, 2026 covers version 5.8.10 at the December 2 commit.

## What was useful

A quiet worker can still own a file. The [command line recovery code](https://github.com/Yeachan-Heo/oh-my-claudecode/blob/a1ae209c28689111e35f71886a04f4ebf61d3188/src/team/recovery-saga.ts#L59-L75) asks whether the worker still runs.
If it cannot tell, recovery stops before it assigns the work again.
A [test](https://github.com/Yeachan-Heo/oh-my-claudecode/blob/a1ae209c28689111e35f71886a04f4ebf61d3188/src/team/__tests__/recovery-saga.test.ts#L167-L175) expects only that first call.

This gives a useful test for future changes. Keep a worker alive but delay its report.
A second writer on the same files counts as a failure.
Repeat with a worker that stopped. One replacement can finish its work.

## What did not fit

The [team skill](https://github.com/Yeachan-Heo/oh-my-claudecode/blob/a1ae209c28689111e35f71886a04f4ebf61d3188/skills/team/SKILL.md#L391-L397) gives different advice.
It allows a new assignment after ten minutes without messages on a stalled task.
The [Claude Code team model](https://code.claude.com/docs/en/agent-teams) uses shared tasks and messages.
The marketplace keeps one coordinator in charge of assignments.
Its batch workflow already orders dependent edits and reviews each task and the combined result.

The command line route adds terminal sessions and worker programs.
A Codex worker needs its own client.
The team skill alone does not supply the recovery code.

## Decision

Keep the current workflow. No candidate earned a trial.
This review found no case where the current workflow started a second writer on a live task.
It compared source files and test expectations. It did not run either client or measure a cost advantage.
