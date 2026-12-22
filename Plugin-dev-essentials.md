# Plugin: dev-essentials

`dev-essentials` holds cross-stack workflows to plan, implement, review, and document changes, and to keep git and pull requests in order. It is the base plugin of the marketplace. Its source is in [`essentials/dev-essentials`](https://github.com/Vasar007/vasar-plugins-marketplace/tree/main/essentials/dev-essentials).

Install it:

```text
/plugin install dev-essentials@vasar-plugins-marketplace
```

## Requirements

- The `gh` CLI with a sign-in for the units that read or post pull requests. A GitHub MCP server is an optional second route.
- A POSIX shell and Python 3 for the units that run scripts, for example `bug-hunt`, `review-loop`, and `merge-worktree-projects`. On Windows, use Git Bash.
- Git for the units that work with branches and worktrees.

## What it holds, by job

This list is a map, not a full list. Ask Claude, or read the folders [`skills`](https://github.com/Vasar007/vasar-plugins-marketplace/tree/main/essentials/dev-essentials/skills), [`commands`](https://github.com/Vasar007/vasar-plugins-marketplace/tree/main/essentials/dev-essentials/commands), and [`agents`](https://github.com/Vasar007/vasar-plugins-marketplace/tree/main/essentials/dev-essentials/agents) for all units.

### Build a task from start to end

- Skill `feature-pipeline`: runs one task through a gated pipeline of subagents in an isolated git worktree. You must name it to start it.
- Skill `research-implement-review-report`: research, plan, implement, review, and report for one task in one session.
- Command `implement-task`: works one task end-to-end, with research, a plan, the implementation, a review, and a report.
- Skill `implement-batch`: implements several related tasks in one branch or worktree.
- Command `implement`: implements the tasks of a plan file.

### Review

- Skill `prove-algorithm` examines one claim. For example, ask `/dev-essentials:prove-algorithm Does the termination proof still hold with byte indices?`
  Supply the implementation or pseudocode, the input range and any earlier proof. The answer gives the scope, an argument or a counterexample, and any missing evidence.
  See [[Research-Pstack-Algorithm-Proofs]] for a worked example.

- Skill `review-loop`: an iterative multi-agent review of a branch, a pull request, a diff, a spec, or a file. Each cycle reviews, triages, fixes the proven findings, and reviews the fixes again.
- Command `help-review-pr`: reviews a GitHub pull request and writes an HTML report. It edits no code. It can post the findings as comments. The reviewer checks deleted lines at the merge base and added lines at the reviewed head. If the location is unclear, the finding stays in the local report.
- Command `audit-plan` and command `audit-team`: audit a design plan, or review a design from several views.
- Skill `bug-hunt`: a read-only hunt for new bugs in a repository, with its agents `bug-hunter`, `bug-verifier`, and `bug-report-auditor`.

### Pull requests and git

- Skill `process-pr-comments`: handles the review comments of your pull request. It fixes what the comment settles and drafts replies for the rest.
- Skill `merge-pr`: merges one pull request after green checks and a clean merge state. It merges only on your request.
- Skills `compose-pr` and `compose-task`: write a pull request description, or a task description or issue.
- Skills `git-sync`, `git-worktree-management`, and `github-conventions`: rules and steps for rebase, merge, worktrees, and GitHub calls through `gh` or a GitHub MCP server.

### Research and decide

- Skill `research-sources`: reads outside material for one goal of a project, such as an article, a video, or a repository. It gives each point a verdict against the project (`already there`, `no change`, or `candidate`), and it writes one page for each source. It can also search for sources. For a change goal, it reads the license of each source before it allows a copy of text. Readers run in parallel as subagents. Start it with "judge each point of this article against our repository" or "find units like ours". Its option `--goal` takes `change`, `decision`, or `facts`.
- Skill `decision-interview`: interviews you on the open decisions of a plan, an idea, or a research run. It asks the whole frontier of open questions in one message, and it records each answer in a file before the next round. If you run it in the full mode or you are away, it takes the recommended answers and lists them for your review. Start it with "interview me on the open questions" or "grill me on this plan".

The [interview method](https://github.com/Vasar007/vasar-plugins-marketplace/blob/main/README.md#interview-method) credits both public sources. The skill keeps the questions and record rules in its own files. See [the comparison](https://github.com/Vasar007/vasar-plugins-marketplace/wiki/Research-Run-Report#skill-size-and-behavior).

Both skills take the option `--mode` of the work modes, and `research-sources` hands its candidates to `decision-interview`. See [[Research-Skill-Or-Workflow-Note]] for the measure behind them.

### Write and document

- Skills `create-documentation`, `write-markdown`, `generate-xml-docs`, and `create-html-artifact`.
- Skill `trim-artifacts`: trims notes, plans, and handoff files.
- Command `save-context`: saves session context to a file for a later session.

For a local HTML file, use `create-html-artifact`. This includes updates to an offline guide, form or timeline.
For a Markdown guide about a project, start `create-documentation` before you look for the sources.
See [release 8.1.4](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v8.1.4) for both changes.

For an illustrated guide, start with the [guide instructions](https://github.com/Vasar007/vasar-plugins-marketplace/blob/main/essentials/dev-essentials/skills/create-html-artifact/references/visual-guide.md).
This applies to a new page and to an update. Keep each decision next to its warning.
Put each dated example with its source name, time and value where readers can see it with all sections closed.
Try the copy button with and without permission. Compare the command on the page with the text the button copies.
Check diagram labels and arrows in print preview with background printing off.
See [release 8.2.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v8.2.0) for this update.

The [guide workflow](https://github.com/Vasar007/vasar-plugins-marketplace/blob/main/essentials/dev-essentials/skills/create-documentation/references/guides-and-publishing.md) keeps a draft local until you ask to publish.
For an existing page, the skill reads the current revision and inspects any preview before the edit.
After the save, it requests the exact revision in the receipt. It compares the result with your request and the original page.
This includes the position of each picture. A picture count alone cannot show a swap.

If the service returns a different revision, the skill tells you what remains unknown.
If the content differs, it identifies the problem. In both cases it stops without a second edit or a rollback.
See [PR 477](https://github.com/Vasar007/vasar-plugins-marketplace/pull/477) for the tests.

### Conventions and tooling

- Skills `engineering-discipline`, `dotnet-build-test`, `subagent-orchestration`, and `work-modes`: rules that the workflows load.
- Skill `general-conventions`: conventions for PowerShell scripts.
- Skills `optimize-skill`, `audit-personal-conventions`, `promote-conventions`, and `project-claude-md-preamble`: help to maintain skills, conventions, and `CLAUDE.md` files.
- Command `merge-worktree-projects`: merges the Claude Code project folders of git worktrees back into the main folder. It is a dry run by default.
- Agents `code-locator`, `fact-gatherer`, `pr-composer`, and `test-runner`: helpers that the workflows dispatch.

## Short skill texts

Since [release 9.2.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v9.2.0), the workflow skills say what a workflow does and leave the way to the model. The stages, gates, options and report forms did not change. See [[Research-Short-Workflow-Skills]] for the numbers.

Since [release 9.3.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v9.3.0), `git-worktree-management` proves that the merge holds the work before it removes a worktree automatically. If the proof fails or git lists ignored files, the worktree stays.

## Typical requests

- "Run the feature pipeline on issue 123."
- `/dev-essentials:implement-task <issue reference or task description>`
- "Run a review loop on this branch."
- `/dev-essentials:help-review-pr <pull request URL>`
- "Process the comments of my pull request."
- "Merge pull request 42." (The skill merges only after this explicit request.)

## Settings

The plugin has the option `branch_prefix`. It is the first segment of the task branches that the implement workflows create. Leave it empty to use the branch-naming rule of a `CLAUDE.md` file. See [plugin.json](https://github.com/Vasar007/vasar-plugins-marketplace/blob/main/essentials/dev-essentials/.claude-plugin/plugin.json).

## See also

[[Workflows-and-Work-Modes]], [[FAQ]], and the notes-folder rules in [Working across sessions](https://github.com/Vasar007/vasar-plugins-marketplace/blob/main/docs/workflows.md).
