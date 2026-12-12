# How Task Master reports blocked work

[Eyal Toledano, Ralph Khreish and contributors](https://github.com/eyaltoledano/claude-task-master/tree/c0c98d367c55296bfe69e65680625b6db437af02), April 23, 2026, package 0.43.1 and Claude package 0.0.10. Read on December 12, 2026. The root license adds Commons Clause 1.0 to MIT. Retain the copyright, permission and Commons Clause notices. The clause restricts sale as it defines that term. Keep the text out of an MIT-only copy.

## What was useful

[The tests](https://github.com/eyaltoledano/claude-task-master/blob/c0c98d367c55296bfe69e65680625b6db437af02/tests/unit/scripts/modules/task-manager/find-next-task.test.js#L85-L130) show two inputs with the same empty result.
One plan is complete. Blockers prevent progress on the other. Compare the full task list with completed work before reporting success.

## What did not fit

The reviewed JavaScript selector can prefer an active subtask over a new task. A batch with a fixed user order needs that order to hold.
The Claude plugin uses a task server. The Codex profile alone does not establish an equivalent setup.

## Decision

Keep the current task list and review steps. A second scheduler has no proven gain.
No paid evaluation ran.
