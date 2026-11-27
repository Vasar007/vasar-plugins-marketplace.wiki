# Workflows and work modes

This page gives an overview of the gated workflows of `dev-essentials` and of the three work modes. The guide [Working across sessions](https://github.com/Vasar007/vasar-plugins-marketplace/blob/main/docs/workflows.md) has the full rules.

## The main workflows

A gated workflow runs in steps and stops at gates. These are the usual chains:

| Job | Where to start | What it does |
| --- | --- | --- |
| Task to pull request | `feature-pipeline`, `research-implement-review-report`, `implement-task`, or `implement-batch` | Researches, plans, implements, reviews, and reports. `feature-pipeline`, `implement-task`, and `implement-batch` make a git worktree for each run. With `--no-worktree`, they work in the current folder. |
| Review and fix | `review-loop` | Reviews a branch, pull request, or file in cycles. Fixes only the findings that it can prove. |
| Review only | `help-review-pr` | Writes an HTML review of a pull request, and edits no code. |
| Review comments | `process-pr-comments` | Fixes what the comment or the code settles, commits each fix, and drafts replies for the rest. |
| Merge | `merge-pr` | Merges after green checks and a clean merge state, and only on your request. |

Which one to pick:

- You must name `feature-pipeline` to start it. For one task without the pipeline, use `research-implement-review-report` or `implement-task`. For several related tasks, use `implement-batch`.
- For a review that edits nothing, use `help-review-pr`. For a review that also fixes, use `review-loop`.

The usual chain is: build a task, open a pull request, then run `process-pr-comments` for the review.

## The three work modes

Each gated workflow takes the option `--mode`:

- `interactive`: the workflow stops at each gate, and you approve each step.
- `partial`: the default. The workflow reports its plan and goes on. It does not push or open a pull request without your answer or a push flag such as `--commit-push`.
- `full`: the workflow asks no question, except at a hard stop. It ends at its last outward step. For the task workflows, that is the merge of the pull request. For `process-pr-comments`, it is the push of the fixes and the posted replies.

The hard stops hold in every mode: data loss, a change of pushed history, a red default branch, and a security risk. Only you pick the full mode, in your request. A rule in a project file or a memory file cannot pick it. The skill `work-modes` holds the rules.

## One session or a new one

- If the review comes soon after the build, stay in the build session, because its prompt cache is still warm.
- When the build ends, run `/dev-essentials:save-context` in the build session, while the cache is still warm. `research-implement-review-report` and `implement-task` do this step themselves.
- If the review comes after a long pause, start a new session in the same folder, on the branch of the pull request. Then run `process-pr-comments`.
- Start `feature-pipeline` in a new session. It reads its issue itself.
- After a plugin update, start a new session for the next workflow skill.

The guide gives the eval numbers behind these tips.

## Where the notes go

The workflows write plans, research files, reports, and drafts into a notes folder. A folder that you name wins. Then a folder that the `CLAUDE.md` of the repository names. Then the task folder of a KB clone. Else `~/claude-notes/<repo>/<branch>/`. See [[Plugin-kb]] for the KB.

## Push and merge safety

No skill merges a pull request on its own. The skill `merge-pr` merges only after you ask for the merge, and a full mode that you picked counts as that request. The rules against a force push and `--no-verify` are text in the skills. To enforce them, add the permission rules of the [permissions guide](https://github.com/Vasar007/vasar-plugins-marketplace/blob/main/docs/permissions.md) to your own configuration.

Related: [[Plugin-dev-essentials]], [[FAQ]].
