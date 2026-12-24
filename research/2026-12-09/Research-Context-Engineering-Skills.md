# Research: the skills for context engineering

The source is the repository [`muratcankoylan/Agent-Skills-for-Context-Engineering`](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering), commit `9f062ca` of November 26, 2026, plugin version 2.6.0. The analysis ran on December 9, 2026. It judged each point against the units of `dev-essentials`, the hooks, and the eval docs. No point became a candidate.

## TL;DR

- [What the source is](#what-the-source-is): 20 skills for people who build agent systems, a research loop, and a router benchmark. MIT license.
- [What was useful](#what-was-useful): four claims of the skills match their primary sources. The measure of compression gives a reason to watch the file list of a compaction summary.
- [What was not useful](#what-was-not-useful): a table of 46 points. 30 are already in a unit, and 16 get no change.
- [Rules that a tool can hold](#rules-that-a-tool-can-hold): the marketplace already holds the main ones in tests.
- [State of each candidate](#state-of-each-candidate): no candidate, so no change shipped.
- [Not confirmed](#not-confirmed): most numbers of the skills.
- [Corrections of December 24, 2026](#corrections-of-december-24-2026): the reason of CE12.

## What the source is

Context engineering is the choice of each token that goes into the context window of a model. The 20 skills cover four groups. The first group is about context: its limits, the loss of quality in a long context, compression, the prompt cache, and compaction that the model controls. The second group is about design: many agents, briefs for long runs, memory stores, tool design, and files as context. The third group is about operation: evaluation, LLM judges, the program around the model, and loops that improve themselves. The last group holds project planning and a model of beliefs and goals.

The author tests the skills in three stages. A script scores the structure of each skill. A router benchmark gives a model only the skill descriptions and asks it to rank the skills for 50 prompts. Four models ran it 3 times each. Top-1 accuracy was 0.92 for Gemini 3.1 Pro and 0.84 for Claude Opus 4.7. The third stage runs real tasks with and without a skill. It has one task and no published run. So no measure shows that the body of a skill helps an agent, and the plan of the author says so.

The license is MIT. A copy needs the copyright line and the license text. No copy was proposed.

## What was useful

Four claims match their primary sources:

| Claim of the skills | Primary source |
| --- | --- |
| Systems with many agents use about 15 times the tokens of a chat. Token use explains 80 percent of the variance in BrowseComp. | [Anthropic, June 13, 2025](https://www.anthropic.com/engineering/multi-agent-research-system) |
| Only half of the models that claim 32K tokens keep their quality at 32K. | [RULER, 2024](https://arxiv.org/abs/2404.06654). These models are older than the current models. |
| A model that controls its own compaction can score higher under a tight budget, and models differ a lot. | [Devoto and others, November 25, 2026](https://arxiv.org/abs/2611.34147) |
| A structured summary scored 3.70, against 3.44 and 3.35 for two other methods. The file list was the weakest part of each method. | [Factory, December 16, 2025](https://factory.com/news/evaluating-compression) |

The last measure is the nearest to a change. The `PreCompact` hook of `dev-essentials` adds two items to a compaction summary: the test results and the facts with no proof. A third item for the files of the session is possible. It is not a candidate for three reasons. The default summary of Claude Code already has a section for files. An earlier measure found that a third line for commits gave no gain. No real compaction shows a lost file path. If a real compaction loses a path that the session needs, the point opens again.

## What was not useful

Each point is already in a unit, needs a part that a plugin does not own, or has no recorded failure. Paths are in `essentials/dev-essentials/`.

| Id | Point | Verdict | Reason |
| --- | --- | --- | --- |
| CE1 | Load little, and load more on demand. | already there | Rule 1 of `subagent-orchestration` keeps long reads out of the main context. |
| CE2 | Put critical rules at the start or the end. | already there | An earlier measure placed a rule first in its section. On Sonnet it then held in 5 of 6 runs, against 3 of 12. |
| CE3 | Compact at 70 to 80 percent of the window. | no change | Claude Code owns the trigger. The numbers come from older models. |
| CE4 | Remove a wrong fact. Do not add a correction on top. | no change | A subagent starts clean. No unit text can remove context. |
| CE5 | Name the source that wins in a clash. | already there | The choice of the user outranks the model matrix. |
| CE6 | Split unrelated tasks into separate contexts. | already there | Rules 1 and 3 of `subagent-orchestration`. |
| CE7 | Measure tokens per task. | no change | The evals measure the cost of a whole run. No unit compresses. |
| CE8 | Keep the file list in a summary. | no change | See [What was useful](#what-was-useful). |
| CE9 | A summary with fixed sections loses less. | already there | The `PreCompact` hook adds two measured items. |
| CE10 | Test a compaction with probe questions. | already there | The case `ch-check-results` asks for each planted fact. |
| CE11 | Merge new facts into a saved summary. | already there | `save-context` merges into the existing file. |
| CE12 | Early turns hold constraints. | already there | The default summary keeps the requests of the user. (corrected on 2026-12-24, see below) |
| CE13 | A summary can invent a number or a path. | already there | The hook marks each fact with no proof. |
| CE14 | Mask old tool output. | no change | Claude Code owns the transcript. |
| CE15 | Keep the prompt prefix stable for the cache. | no change | The hooks add text at the start or at a compaction, not in each turn. |
| CE16 | If the gain is more than the cost, partition the work. | already there | `subagent-orchestration` names the cost of each dispatch. |
| CE17 | Measure per model who compacts. | no change | A plugin cannot change who compacts in Claude Code. |
| CE18 | The model edits its own context as a file. | no change | A design of the serving stack. |
| CE19 | Share state through the KV cache of the worker. | no change | Needs control of the serving stack. |
| CE20 | A subagent exists to isolate context. | already there | Rule 1 sends work by its kind. |
| CE21 | Many agents cost many more tokens. | already there | Rule 1 names the cost of a dispatch. |
| CE22 | A supervisor paraphrases a worker and loses detail. | already there | Rule 2 passes user text word for word, and the orchestrator reads the verbatim result lines. |
| CE23 | Cap a supervisor at 3 to 5 workers. | no change | A limit with no measure. |
| CE24 | Workers return a short fixed form. | already there | The fact map of the orchestrated review has a cap of 150 lines. |
| CE25 | Agreement of agents with one model is weak evidence. | already there | In `audit-team`, agreement changes only the bucket of the report. A merit triage decides each fix. |
| CE26 | Pass state between agents in files. | already there | The `bug-hunt` agents and the trim planners write files. |
| CE27 | A brief lists the outcomes that do not count as done. | no change | `engineering-discipline` forbids a weakened test and asks for verbatim proof. No record shows a near miss returned as done. |
| CE28 | Only a finding with evidence blocks. | already there | Each review finding shows how it fails, or says that it cannot. |
| CE29 | The orchestrator writes the work of a worker itself. | no change | Issue #331 covered a skipped review loop. The maintainer closed it with no change. |
| CE30 | A progress claim points to a tool result. | already there | Rule 5 of `engineering-discipline`. |
| CE31 | Send a failed test back with a limit of tries. | already there | The model ladder and the fix round limit of `trim-artifacts`. |
| CE32 | A test must fail once on a known bad input. | already there | Rule 8 of `engineering-discipline`. |
| CE33 | Keep the brief lean. | already there | The brief list of `subagent-orchestration`, and the rule to remove instructions that the base follows. |
| CE34 | Start with file memory. | no change | The marketplace ships no memory store. |
| CE35 | Old facts go stale. | no change | No unit stores facts across sessions. |
| CE36 | Write long output to a file, and read it in slices. | already there | `code-locator` and `test-runner` return small results. |
| CE37 | Keep a plan in a file. | already there | The progress files of the long workflows. |
| CE38 | An agent writes learned rules into its instructions. | already there | Rule 9 of `engineering-discipline` sends a repeated correction to a guard first. |
| CE39 | A tool description gives the job, the use, and the result. | already there | The agent descriptions follow this form. |
| CE40 | An error tells the agent what to change. | already there | The scripts print each refusal with its reason. |
| CE41 | Use fully qualified MCP tool names. | already there | `subagent-orchestration` names the full tool names. |
| CE42 | Fewer tools with clear limits route better. | already there | A listing budget test and near-miss trigger cases. |
| CE43 | Use a judge of another model family. | no change | The eval tool runs only Claude models. Most graders are regex graders. |
| CE44 | Give an LLM judge a rubric and a position swap. | no change | Each judge grader names the exact fact that passes. No grader compares two answers. |
| CE45 | Use many cases, a negative control, and several runs. | already there | Each case must fail at the base. Hold suites and near-miss cases are the controls. |
| CE46 | Align the body with the description, and accept a change only with no drop elsewhere. | already there | The `optimize-skill` audit and the hold suites. |

Four skills describe systems that the maintainer does not build. They cover the program around the model, the security of instruction files, hosted agents, and beliefs and goals. The table does not list their points one by one.

## Rules that a tool can hold

The marketplace already holds the main rules of the source in a tool. The `PreCompact` hook keeps the test results in a summary. A test caps the cost of the skill listing. Near-miss trigger cases keep each unit off the words of its neighbor. A test parses the frontmatter of each unit.

One more test is possible: the flags that a skill text names for a script must exist in that script. No recorded drift asks for it, and an earlier probe showed that agents report such a defect by themselves. So no change now.

## State of each candidate

No candidate, so no change shipped and no eval ran.

## Not confirmed

- Most numbers of the skills. Examples are 10 to 40 percent less recall in the middle of a context, and a quality cliff at 8K to 16K tokens. The analysis did not fetch their sources.
- That the Anthropic method of the Factory measure is the `/compact` prompt of Claude Code.
- That the default compaction summary of Claude Code has a section for files. This comes from a memory of the prompt, not from a doc.
- Each verdict "no record of the failure". The analysis searched the project notes and found no such record.

## Corrections of December 24, 2026

- CE12: the page relied on the default summary of a compaction. The [Claude Code docs](https://code.claude.com/docs/en/how-claude-code-works) say that detailed instructions from early in the conversation can get lost. The verdict stays already there, because progress files and the instructions files hold such rules.
