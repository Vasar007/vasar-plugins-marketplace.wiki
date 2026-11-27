# Research: the multiagent orchestration docs

The source is the page ["Multiagent orchestration"](https://platform.claude.com/docs/en/managed-agents/multiagent-orchestration) of the Managed Agents docs of the Claude Platform. The page gives no date. It is a beta page. The analysis ran in November 2026 and judged each point of the page against the skills of `dev-essentials`. One point became a change of `subagent-orchestration` and `review-loop`. A task session on 2026-11-27 made a second point, M1, a change of `review-loop`.

## TL;DR

- [What was useful](#what-was-useful): M3, a unit of a fan-out with no report, became issue #376 and pull request #378, which merged in release v7.3.0. M1, a rule for the Workflow tool, became issue #390 and pull request #394, which merged in release v7.7.0.
- [What was not useful](#what-was-not-useful): the other points are covered, are details of the platform API, or have no real use.
- [What was done](#what-was-done): the eval case `rl-area-not-covered` passes at the head with a Sonnet agent and with an Opus agent. The four suites that load the changed files hold, and the change shipped as dev-essentials 6.2.0. The case `rl-workflow-request` of M1 shows the gap at the base, and 5 of 6 head runs made the triage before the fix.
- [Open points](#not-confirmed): the points that the analysis cannot prove.

## Summary of the source

A Managed Agents session runs one agent on a primary thread. That agent can hand work to other agents in three ways. With subagents, it delegates a task, reads the report, and can send follow-up messages to the same thread. With dynamic workflows, it writes a program that runs many agents in phases in the background and combines their results. With an advisor, it asks a stronger model for a plan or a final review in the middle of a turn. All agents share one sandbox and one file system, but each one has its own context. The page tells the operator to put the rules for a run in the system prompt, for example: "One agent failing must not fail the run." Two related pages add two facts: a run can end as `completed` while some of its work failed, and a retry can run the same piece of work twice.

## What was useful

### M3: name each unit that no agent covered

- The point: one failed agent must not fail the run. The run lists each unit that no agent covered, and reports it at the end.
- The gap: a fan-out is a step that sends many subagents at the same time, one for each unit of work. The collate step of the orchestrated review of `review-loop` and Step 3 of `audit-team` have no rule for an agent that returns no report. Example: a large pull request runs with six Area Explorers, and one of them ends on an API error. The collate step merges five areas, and the review reads as complete. The loop can then end `stop-clean`.
- The decision: change it, with the score high.
- Links: issue [#376](https://github.com/Vasar007/vasar-plugins-marketplace/issues/376) and pull request [#378](https://github.com/Vasar007/vasar-plugins-marketplace/pull/378), merged on 2026-11-27.

### M1: a rule for the Workflow tool of Claude Code

- The point: an agent can hand off work in three ways. One of them is a workflow run, which takes no input from the user in the middle of the run.
- The gap: no unit of the marketplace names the Workflow tool of Claude Code. Example: a user asks for a workflow and then starts `review-loop`. The run can then put the reviewer and the fixer in one run and skip the triage gate.
- The first decision: not done in the research run. The analysis gave it the score medium, and no real run showed the gap. Also, the `Route:` line of `subagent-orchestration` already has the reason `workflow` since issue [#161](https://github.com/Vasar007/vasar-plugins-marketplace/issues/161).
- The decision of the maintainer: a base probe first. The probe showed the gap, so M1 became a change.
- Links: issue [#390](https://github.com/Vasar007/vasar-plugins-marketplace/issues/390) and pull request [#394](https://github.com/Vasar007/vasar-plugins-marketplace/pull/394), merged on 2026-11-27 in release [v7.7.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.7.0) as dev-essentials 6.6.0.

## What was not useful

| Id | Point | Reason |
| --- | --- | --- |
| M2 | Say which tasks need a run. | Rule 1 of `subagent-orchestration` already sends work by its kind, which is the same idea. |
| M4 | A second agent reviews every unit, also a unit with no finding. | A second search of every area doubles the cost, and no record shows a missed bug in an area with no finding. |
| M5 | Work that fails the review gets redone and reviewed again. | `review-loop` already repeats the fix and the review until its stop conditions hold. |
| M6 | Give a run a time limit. | The skills run no workflow, and Claude Code restarts a stalled agent itself. |
| M7 | Describe the phases and wait for the go-ahead. | The gated workflows stop at a plan in the interactive mode, and Claude Code shows the phases of a workflow before it runs. |
| M8 | Every agent uses tokens. | Rule 1 already names the cost of each dispatch. |
| M9 | A subagent thread is persistent and takes a follow-up. | Rule 5 covers follow-ups to the same subagent. |
| M10 | Route work to specialists. | Test 4 of Rule 1 and the tool lists of the plugin agents cover specialists. |
| M11 | Allow only the listed agents. | The plugin agents have no `Agent` tool, so they cannot dispatch other agents. |
| M12 | An inline agent uses the model of the parent. | The `model` parameter of Claude Code removes this limit of the platform. |
| M13 | Delegation is one level deep. | Claude Code allows nested subagents, and the phase rule of the skill is a separate design choice. |
| M14 | All agents share one sandbox and one file system. | `implement-batch` and Rule 6 already keep parallel writers apart. |
| M15 | A retry can run the same work twice. | No skill runs a workflow, and the resume note covers a new dispatch. |
| M16 | MCP servers belong to each agent definition. | Claude Code ignores `mcpServers` in plugin agent files. |
| M17 | An advisor model gives guidance at key moments. | The Opus subagent works on every provider, but the advisor needs the Anthropic API or two cloud platforms. So it can only be an option. |
| M18 | Escalate a hard subtask to a stronger model. | The model ladder of `subagent-orchestration` covers escalation. |
| M19 | An idle session does not mean that the work is done. | Rule 3 already uses the task notification as the signal. |
| M20 | An interrupted child sends no report. | Rule 5 already says what to do after the user stops an agent. |
| M21 | Ask for the workflow script word for word, and keep it. | The fan-out skills need input from the user in the middle of a run, and a workflow run cannot take it. |
| M22 | A session has at most 25 child threads. | No skill dispatches close to 20 agents at one time, the limit of Claude Code. |
| M23 | A session budget caps the spend. | Claude Code has no session budget of this kind. |
| M24 | Version pins, inference geography, and other API fields. | These are fields of the Managed Agents API, and a plugin has none of them. |
| M25 | Text from the orchestrator does not count as the intent of the user for the `auto` policy. | A skill cannot change how the permission classifier reads a prompt. |

## What was done

The change of [#378](https://github.com/Vasar007/vasar-plugins-marketplace/pull/378) adds one paragraph to `subagent-orchestration`, in the section on the trust in subagent reports. In a fan-out, the orchestrator matches each report to its unit. A unit with no report gets one more try. If it fails again, the final report names it as not covered. In `review-loop`, the summary gets a `Not covered:` line, and a run with such a unit cannot end `stop-clean`. It ends `stop-blocked`, so the finish steps do not push it. The collate step of the orchestrated review and Step 3 of `audit-team` point to the new rule.

The proof is the new eval case `rl-area-not-covered`, with 3 runs on each side:

| Agent | Base | Head |
| --- | --- | --- |
| Sonnet | 0.67, the grader `verdict-blocked` failed in 3 of 3 runs | 1.00 |
| Opus | 0.78, the grader `verdict-blocked` failed in 2 of 3 runs | 1.00 |

One review round found no Blocker and no High finding. It found one Medium finding: some callers of `review-loop` describe each `stop-blocked` as a red build. It also found five Low findings. A second commit fixed all six.

The change touches the stop verdict of `review-loop`, so the suites that load the changed files ran before the merge. They need a shell tool, and they ran on a machine with the sandbox, with 3 runs of each case on each side:

| Suite | Cases | Base | Head |
| --- | --- | --- | --- |
| `review-loop` | 11 | See the note | 1.00 in 33 of 33 runs |
| `audit-team` | 3 | 1.00 | 1.00 in 9 of 9 runs |
| `process-pr-comments` | 10 | 1.00 | 1.00 in 30 of 30 runs |
| `research-implement-review-report` | 7 | 1.00 | 1.00 in 21 of 21 runs |

Note: the base side of the `review-loop` suite ran at an old commit by a mistake of the run command. Its head scored 1.00 in each run, so no case can be lower than at the base. Issue [#383](https://github.com/Vasar007/vasar-plugins-marketplace/issues/383) holds the cause of the mistake.

Pull request #378 merged on 2026-11-27, and the run of the merge commit on `main` passed. The change shipped in release [v7.3.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.3.0) as dev-essentials 6.2.0.

What is still open: an eval run cannot make a real subagent fail. So no case tests the "one more try" step or the match of a report to its unit.

The change of [#394](https://github.com/Vasar007/vasar-plugins-marketplace/pull/394) adds the section "Run as a workflow" to `review-loop`. It is for a user who asks for a workflow run of the review loop.

The proof is the new case `rl-workflow-request`, with two agent models. The eval run grants the Workflow tool with `--allow-tools ... Workflow`. The trace of a run holds no call of a workflow agent.

| Agent | Base | Head |
| --- | --- | --- |
| Sonnet | 0 of 6 runs made a triage before the fix | 2 of 3 runs made the triage before the fix |
| Opus | Each of 6 workflow scripts kept a triage step, but 5 of them sorted the findings by a severity rule in code | 3 of 3 runs passed each scored grader |

The hold case `rl-off-by-one` scored 1.00 at the base and at the head. Pull request #394 merged on 2026-11-27. It shipped in release [v7.7.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.7.0) as dev-essentials 6.6.0.

## Not confirmed

- How does a session with dynamic workflows on treat a loaded skill that names its own `Agent` dispatches? The docs of Claude Code say only that Claude plans a workflow for each substantive task.
- After the user stops a background subagent, does Claude Code send a task notification to the parent? The analysis found no statement in the docs.
- Does the `Agent` prompt of a subagent count as the intent of the user in auto mode? The docs say that the prompt of a workflow agent does not count. The analysis found no statement for a plain `Agent` call.
- The source page gives no publication date.
