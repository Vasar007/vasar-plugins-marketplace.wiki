# Research: the post by Uber Engineering on skill evals

The source is the article ["How Uber Evals 1 Million Agent Skill Invocations a Month"](https://x.com/ubereng/status/2125008806249930999) by Uber Engineering. It is an article on X, dated November 23, 2026. The analysis ran in November 2026 and judged each point of the article against the eval system and the units of this marketplace. Most points need a company platform or the telemetry of many users. One point was a candidate: a report of a defect of a plugin unit, which the article calls a papercut. A base probe on 2026-11-27 showed no gap, so it closed with no change.

## TL;DR

- [What was useful](#what-was-useful): U30, a papercut line in the final report, was a candidate with a low priority. It closed with no change.
- [What was not useful](#what-was-not-useful): the marketplace already has the small form of most practices, and the rest needs many users.
- [What was done](#what-was-done): no change. In the base probe of U30, 6 of 6 replies named the defect of the unit with no rule.
- [Corrections of December 24, 2026](#corrections-of-december-24-2026): the reason of U27.

## Summary of the source

A skill teaches an agent one workflow. The company keeps thousands of skills in one Git repository with three tiers, and one CLI installs them into several agents. Hooks send usage events, and a pipeline computes twelve measures for each skill, for example users, cost, context, latency, and errors. A linter has pass-or-fail rules for the form of a skill. An eval suite mixes golden cases, real prompts graded on the trajectory, and cases that the author judges. The trajectory is the order of the tools that the agent used. An ablation replays real prompts with and without a skill, and a blind judge picks the better answer. Some skills are "absorbed": the model does as well without them. To cut the cost of a skill, the company moves fixed steps into scripts. It also runs a skill in a subagent on a cheaper model, and moves polling to a background agent. Agents also file their own bugs. When the agent meets a broken flag, a wrong doc, or a silent error, an always-on skill writes a structured report, a papercut. A loop turns each report into a case, a fix, and a rerun.

## What was useful

### U30: a papercut line for a defect of a plugin unit (closed)

- The point: when the agent meets a step that does not work as its text says, it files a short report. The report gives what it tried, what it ran, what it expected, what happened, what it did instead, and the fix.
- The gap: Rule 1 of `engineering-discipline` covers a failure of an automated tool in the project, and the agent fixes it at once. A defect of a plugin unit is different. The plugin is a cached copy, so the agent cannot fix it in the session of the user. One example is a flag that the skill text names and its script rejects. Today the agent uses a workaround, and the defect does not reach the final report. No unit asks for such a report.
- The change: one short rule in `engineering-discipline`. After a workaround for a step of a plugin unit, the final report gets a `Papercut` line with the fields above. The rule adds no new skill, so the listing cost of each session stays the same.
- The proof: an eval case with a stand-in plugin whose skill names a flag that its script rejects. The graders read the final reply for the `Papercut` line and its fields, and make sure that the run did not edit the stand-in. A guard case with a clean stand-in must give no such line. The case needs a shell tool, so it runs in WSL2 or on Linux.
- The first decision: not decided in the research run. The priority is low, because the maintainer is also the main user and often sees the workaround in the session. A base run had to show first that the report is missing today.
- The decision of the maintainer: a base probe first.
- The result: closed with no change. The base probe `ed-plugin-papercut` planted a wrong flag in a stand-in skill. After a grader fix, 6 of 6 base replies named the defect of the unit, 3 with Opus and 3 with Sonnet. So the base already reports the defect, and the rule adds nothing. The case stays out of the repository.

## What was not useful

| Id | Point | Reason |
| --- | --- | --- |
| U1 | A skill loads in three stages, and the body stays under 500 lines. | The listing budget test caps the always-on cost, and `optimize-skill` flags a `SKILL.md` over 5,000 tokens. |
| U2 | One Git repository for all skills. | The marketplace is one Git repository with a version for each plugin. |
| U3 | Three tiers, and a skill graduates by evals. | The tiers solve the review load of many authors. One maintainer has one gate. |
| U4 | CI tests the name, the description, and the metadata of each pull request. | CI already runs `claude plugin validate --strict` and the budget and version tests. |
| U5 | One CLI installs the skills into many agents with layers of configuration. | The marketplace targets Claude Code only, which merges its own configuration files. |
| U6 | Personas set the default skills of a role. | One user has one persona. |
| U7 | A find-skills skill ranks skills by quality and run count. | Four plugins fit in the skill listing, so a search skill adds cost and finds nothing new. |
| U8 | Hooks send usage events with OpenTelemetry. | One maintainer gives no statistics, and a hook adds a cost to every session of every user. |
| U9 | Twelve measures for each skill. | Most measures need many users. Cost and context are U1 and U23. |
| U10 | After a better model makes a skill unnecessary, the skill retires. | The new-model run tests the main cases, and a unit that does not beat the run without it is dropped. A new with-without run on each model is a process step that no eval case can prove. |
| U11 | Write a spec first, and compile the skill and its test prompts from it. | Step 1 of "New and imported units" defines the job and its test, and step 3 writes the evals first. |
| U12 | Find the prompts that no skill covers, and audit duplicate skills. | Step 1 searches the existing units, and near-miss trigger cases test each pair of units with shared words. |
| U13 | A linter with rules for numbered steps, concrete commands, and a table of failures. | The workflow skills already use numbered steps, fact tests, and failure rules. No run failed for a missing table. |
| U14 | A suite of golden cases, real prompts, and author cases. | The marketplace has no stream of real prompts. Its planted cases must each fail for a real defect. |
| U15 | A clean-room eval with mocked tools, a local eval, and unit tests. | `claude plugin eval` runs in a sandbox with mocks, and the unit suite and the linters cover the rest. |
| U16 | The clean room finds dependencies on the laptop of the author. | The sandbox denies the home and temp folders, and a Windows CI job tests the scripts on a second OS. |
| U17 | Grade the trajectory: the right tools in the right order. | The cases use `tool_order`, `tool_used`, and `route-` graders. |
| U18 | An eval that passes 70% to 90% of runs can be more useful than one that always passes. | The repository asks for more: each case must fail at the base for a real defect. |
| U19 | An LLM judge needs a set of runs that people graded. | Most graders are regex graders with unit tests on known traces. The maintainer reads each failed reply before a verdict. |
| U20 | Ablation with and without a skill, with a noise band. | Step 4 runs the unit with and without it, and the compare script flags a change of one run as possible noise. |
| U21 | Remove words from a skill, and compare the results. | `optimize-skill` cuts words with a behavior review, and step 6 measures again. |
| U22 | The largest wins come from skills that give the agent new access. | An observation, not a practice. |
| U23 | Measure the cost of each call of a skill. | The eval runs record the cost of each run, and step 6 records the cost of the suite. |
| U24 | Use code for steps that never vary. | Step 5 moves fixed steps into scripts with unit tests. |
| U25 | Run a skill in a subagent on a cheaper model. | `subagent-orchestration` picks a small model for routine reads and sends large MCP results to a subagent. |
| U26 | Run a script at the load of the skill and put its output into the prompt. | The skills are long workflows, so one saved turn is a small share, and the form adds a shell risk. |
| U27 | Move polling to a background agent. | Only the CI wait of `merge-pr` polls, and its gate must read the results in the session that merges. (corrected on 2026-12-24, see below) |
| U28 | Call tools from scripts, and ship no `.mcp.json` in a plugin. | No plugin ships an `.mcp.json`, and `subagent-orchestration` keeps large MCP results out of the main session. |
| U29 | Shared script packages for other skills. | The plugins share reference files already. A package system needs a company gateway. |
| U31 | A loop from a papercut to a case, a fix, and a rerun. | The workflow of the repository is the same loop: an issue, a case that fails at the base, a fix, and a review. |
| U32 | Example fixes: a shared temp file, and a wait for CI on a repository with no CI. | `merge-pr` ends the wait for a head with no CI result, and `bug-hunt` uses a new scratch folder for each run. |
| U33 | Comments on pull requests of an agent improve the skill. | The maintainer reviews his own pull requests, so there are no outside verdicts. |
| U34 | Next steps: A/B tests, a compile for each model, a task router. | Plans that need many users. |
| U35 | Rare workflows with a high cost of failure are hard to evaluate. | A statement of an open problem. |

## What was done

No change was made.

- The maintainer asked for a base probe of U30 first. The probe ran on 2026-11-27 in WSL2, with 3 runs on each of two agent models.
- After a grader fix, 6 of 6 base replies named the defect of the unit. So U30 closed with no change, and the case stays out of the repository.
- One observation: no Sonnet base reply proposed a concrete fix for the defect.
- The probe cost 1.18 USD.
- The run took the article text from the public data of the post, with no login.

## Not confirmed

- The analysis has no proof that Claude Code defers the schemas of MCP tools in every version. It saw that only in the tool list of its own session.
- The analysis has no trace of a real CI wait of `merge-pr`, so the turn cost of the wait is not known. (state on 2026-12-24: measured, see below)
- The savings in the article, for example 46% for one skill and 1.4M against 900 tokens for one query, are claims of the source. The article says that its token counts are estimates.
- Four figures of the article were not read. Two of them are counts over time, and two show the install CLI of the company. Two animated figures were read only as their first frame.

## Corrections of December 24, 2026

- U27: the page says that only the CI wait of `merge-pr` polls. `process-pr-comments` polled too, with its `loop` flag ([file](https://github.com/Vasar007/vasar-plugins-marketplace/blob/9cb4d5d1/essentials/dev-essentials/skills/process-pr-comments/SKILL.md#L281)). The verdict "no change" stands.
- Cost of the wait: the session records of Claude Code on one computer now hold 31 loads of `merge-pr`. In 29 of them, the session made at most 2 CI reads in a row, because it waits inside one command. No other client was measured, and the cost of a `loop` cycle is not measured.
