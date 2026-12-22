# Eval design and hillclimbing

[Lance Martin, claude.dev](https://claude.dev/blog/automating-eval-design-and-hillclimbing/), September 28, 2026, and the documentation of [Eval Builder](https://code.claude.com/docs/en/eval-builder). Read on December 21 and 22, 2026.

An eval is a set of tasks with a grader that gives a score. Hillclimbing changes one thing at a time. If the score improves, the change stays. The most useful point for the marketplace is about full scores: if the base already passes, measure cost and not quality.

## What was useful

- A good task is one where two experts give the same verdict. The task states everything that the grader tests.
- If a stronger model does not score higher, suspect the task or the grader.
- If a task fails in every run, suspect the task first.
- At about 95 percent on the base, the eval has no room to show better quality. Aim for lower cost with the same quality.
- Read a sample of graded transcripts before you trust a score. Run the grader twice on the same output.
- The judge must not be the model under test.
- Keep a part of the cases away from the tuning. If only the visible part improves, the change fits the test and not the work.
- Never copy the content of a failed case into the prompt.
- If the gain is inside the noise, do not merge.

The article shows two examples. A support benchmark had 44 tickets, and 14 of them stayed hidden. The final setup scored 90.5 percent on the hidden part against 78.6 percent before, at about one fifth of the cost. The `claude-api` skill went from 66 to about 88 percent. A part of that gain came from the repair of wrong tasks and graders.

## The commands

`/claude-api build-eval` builds an eval inside your code. `/claude-api hillclimb` improves a prompt, a skill or a configuration against it. Both stop for your approval at fixed points.

`/eval-builder` has a different job. It runs `/code-review` on old pull requests that introduced a known bug. Then it helps you write rules for `REVIEW.md`. It can also test a classifier of Claude Approvals. The documentation asks for at least 20 pull requests with a bug and as many without one before you compare rules. The command is in public beta and needs Claude Code 2.1.346 or later.

## How our own comparison holds up

We compared the short skills of [release 9.2.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v9.2.0) with the long ones. This table judges that work by the advice of the article.

| Advice | State | Evidence |
| --- | --- | --- |
| Judge and tested model differ | Met | Opus 5.6 did the work, and Sonnet 5.5 judged it. |
| At a full score, measure cost | Met | All eight paired cases scored 1.00 on both sides. We compared cost and loaded text. |
| Read the transcripts | Met | Three failed cases were errors of the grader. Two of them missed a file that the agent wrote through the shell. |
| Several runs for each side | Partly met | Each side had one to three runs. That shows a direction and no exact gain. |
| Hidden cases | Not met | The report names no case that stayed hidden during the edits. |
| One change at a time | Not met | One pull request shortened six skills. The result does not show which cut saved the cost. |

## Decision

| Point | Verdict | Reason |
| --- | --- | --- |
| Use `hillclimb` for a skill of the marketplace | Candidate | A good first test is one skill with a stable suite and a cost goal. No run was made. |
| Use Eval Builder for the skills | No change | It tests `/code-review` and classifiers. It does not test a plugin skill. |
| Hidden cases in the next comparison | Candidate | Choose them before the first edit, and run them once at the end. |
