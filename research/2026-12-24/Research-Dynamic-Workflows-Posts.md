# Two posts on dynamic workflows

The two sources, both read on December 24, 2026:

- [X article on dynamic workflows](https://x.com/trq212/status/2061907337154367865) by Thariq Shihipar and Sid Bidasaria of Anthropic, June 2, 2026. The [Claude blog](https://claude.com/blog/a-harness-for-every-task-dynamic-workflows-in-claude-code) has the same article.
- [How to master Dynamic Workflows in Claude Code](https://x.com/0xCodez/status/2062127385923776831) by 0xCodez, June 3, 2026.

A dynamic workflow is a script that Claude writes for one task. The script starts many subagents, holds the loop, and returns one result.

The first article is the primary source. It names three failures of a long run in one context: an early stop, a preference for its own results, and a drift from the goal. Then it gives six patterns against them. The second post retells the first one in 14 steps. Each step has a source section or picture in the article. Its own numbers have no source.

## What was useful

One pattern gave a useful habit in a smaller form: search a second time. The article advises more rounds until nothing new comes up. The skill `bug-hunt` searches each area one time by default. We tested a second equal round on the rating code of a C# project. The first hunter found 19 bugs. The second one got that list and reported 4 more, 3 of them of medium severity. We proved one of the 4 in the code.

Two blind tests then compared two leads on other libraries of that project. A judge read the code for each finding.

| Libraries | Request | Hunters | Different real bugs |
| --- | --- | ---: | ---: |
| Input, pipeline and output | One pass | 1 | 19 |
| Input, pipeline and output | Passes until nothing new comes up | 6 | 30 |
| Login, HTTP clients and job start | One pass | 1 | 7 |
| Login, HTTP clients and job start | Two passes | 2 | 11 |

The six passes gave 23, 3, 2, 1, 1 and 0 new real bugs. After the third pass, each hunter gave one bug or none. So two passes are a fair choice for an area with money, secrets or outside services. The first passes of the two leads differ too, and we do not know why. The second pass alone added 3 and 2 bugs. Two pairs of runs show a direction and no rate.

The skill needs no change for this. We first added this sentence to a request: "Search the area again until a pass finds nothing new". The present skill passed 3 of 3 runs. Each run sent a second hunter and stopped after a pass with no new bug. An option for the count of rounds does not exist. The skill then stops and asks, also in 3 of 3 runs.

The six patterns are now in the `workflow-authoring` skill of Claude Code. A copy in the plugins adds nothing.

## Changes since June

The [current docs](https://code.claude.com/docs/en/workflows) and that skill differ from the posts:

- After you leave the session, Claude must start the run again. Finished agents return their saved results. After a changed prompt or a failed agent, later ones run again.
- The word `ultracode` starts a workflow only in a prompt that a person types. A scheduled prompt cannot use it.
- The default size is under 10 agents. This is advice for Claude and not a limit.
- One verifier takes a batch of findings. A panel for each finding needs a request.
- A plugin can hold workflows in its own `workflows/` folder.

## Decision

Line numbers are from commit [`c8005421`](https://github.com/Vasar007/vasar-plugins-marketplace/tree/c8005421). `S/` is `essentials/dev-essentials/skills/`, and `C/` is `essentials/dev-essentials/commands/`.

| Point | Verdict | Place or reason |
| --- | --- | --- |
| Loop until a round finds nothing new | No change | The present skill does it on request in plain words, 3 of 3 runs |
| Match each result to its item, so that no item is lost | Already there | `S/subagent-orchestration/SKILL.md:105` |
| Let a separate agent judge the work | Already there | `S/subagent-orchestration/SKILL.md:48`, `S/bug-hunt/SKILL.md:202` |
| Keep the goal after a compaction | Already there | `S/subagent-orchestration/SKILL.md:59`, `S/review-loop/SKILL.md:9` |
| Fan out and merge the results | Already there | `S/research-sources/SKILL.md:44`, `C/audit-team.md:68` |
| Keep untrusted text away from the agent that acts | Already there | `S/process-pr-comments/SKILL.md:96` |
| Compare two versions of a skill on the same cases | Already there | `docs/evals.md:18` |
| Use no panel of five reviewers for a normal task | Already there | `S/subagent-orchestration/SKILL.md:44`, `C/audit-team.md:28` |
| Tournament, ranking in groups, classifier, generate and filter, rival theories | No change | No real case showed a need |
| One agent and one worktree for each fix of a migration | No change | `S/implement-batch/SKILL.md:60` works on one task at a time by design |
| One verifier for each rule or claim | No change | A script holds a fixed rule better. For the claims of a finished report, an independent review found our errors in this run |
| Save a workflow and ship it in a skill | No change | The Workflow tool belongs to Claude Code, and the plugins also support Codex |
| `/goal`, `/loop`, token budgets, the script functions | No change | Features of the client |

The skill `review-loop` already has rules for a workflow run, see [[Research-Multiagent-Orchestration-Docs]]. They still match the docs.

## Limits

We ran no workflow. These claims have no proof in the posts or in the docs:

- Pairwise comparison is more reliable than a score.
- The words "use 10k tokens" set a limit.
- "9 out of 10 builders" never tried a workflow.
- A run with no limit costs 5 to 10 times more than expected.
