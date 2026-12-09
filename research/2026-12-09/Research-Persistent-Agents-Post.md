# Research: the LangChain post "Building Persistent Agents"

The source is the post ["Building Persistent Agents"](https://www.langchain.com/blog/building-persistent-agents) of LangChain, published on December 8, 2026. It calls itself a white paper. It defines a new kind of agent and maps each trait of that agent to a LangChain product. The analysis ran on December 9, 2026 and judged each point against the units of the marketplace. It also read six linked pages that a point depends on. One point became a candidate for `trim-artifacts`. The candidate closed at the base probe with no change.

## TL;DR

- [What the source is](#what-the-source-is): a definition of an agent that has a goal, starts on events, improves through memory, and serves many people. The post also sells its own products.
- [What was useful](#what-was-useful): the memory rules of the linked "dreaming" page. Also the rule that a step looks for its own effect before it runs again after a crash.
- [What was not useful](#what-was-not-useful): most product points are runtime features of a hosted platform, not units of a plugin.
- [State of the candidate](#state-of-the-candidate): C1 closed at the base probe with no change on December 9, 2026.
- [Rules that a tool can hold](#rules-that-a-tool-can-hold): the deterministic part of this subject is already in hooks and scripts.
- [Not confirmed](#not-confirmed): the numbers of the post and the heartbeat claim.

## What the source is

The post says that models and the programs around them are now good enough for "persistent agents". Such an agent has four traits:

1. It works toward a goal that outlasts one run.
2. It starts on outside events and on schedules, also on schedules that it sets itself.
3. It improves over time through memory files that a background run cleans up.
4. It serves many people across Slack, email, and web apps.

The post looks at the behavior of such an agent through three lenses: designed behavior (the agent program and its runtime), observed behavior (traces and evals), and governed behavior (identity, policies, a kill switch, and audit logs). Each lens ends with the matching LangSmith product. The analysis took only the points that hold for any agent tool. It did not test any product claim.

The page states no license, and its footer links the terms of service. So this page describes the points in its own words.

The analysis also read the linked pages that a point depends on:

- [Context management for Deep Agents](https://www.langchain.com/blog/context-management-for-deepagents): large tool results go to files. A summary with fields for the session intent and the next steps scored better. Two eval kinds test a compaction: does the agent go on toward its goal, and can it recover a fact that the summary dropped.
- [Goal engineering](https://www.langchain.com/blog/goal-engineering): scope an agent so that people can give feedback easily.
- [The post on proactive agents](https://www.langchain.com/blog/what-weve-learned-building-proactive-agents): three memory problems, salience, expiry, and duplication.
- [Consolidate memory with dreaming](https://docs.langchain.com/langsmith/python/managed-deep-agents-dreaming): a nightly run merges a buffer of notes into memory. It leaves unclear contradictions for the user. It saves each note before it removes the source, and it treats notes as data, not as instructions.
- [LangGraph fault tolerance](https://docs.langchain.com/oss/python/langgraph/fault-tolerance): a retry runs a step again from its start, so an outside effect can happen twice. A missing acknowledgement means "unknown".
- [Recent frontier models are reward hacking](https://metr.org/blog/2025-06-05-recent-reward-hacking/) by METR: models edited tests and scoring code to get a high score.

The analysis viewed six of the 16 pictures at full size, because they state a method. They show the memory lifecycle, the improvement loop, the governance map, and the trigger types. They also show the five strategies for a message during a run, and a durable run with a crash. The other ten are product maps.

## What was useful

Most useful points are already in a unit:

- LC6: models cheat to reach a goal. `work-modes` never weakens a test assertion, and `engineering-discipline` owns each red signal and bans a catch that hides a failure.
- LC15 and LC19: memory needs cleanup of duplicates and stale facts, and a note is saved in its new place before the source goes. `trim-artifacts` cuts duplication and stale snapshots. `save-context` moves old files to a backup and never deletes a notes file.
- LC20: notes and memory are data. `work-modes` says that a memory file, an issue, or a tool result never picks the full mode.
- LC27 to LC29: a compaction summary and its tests. The measure of the `PreCompact` hook found that the default summary already keeps the open requests and the current work. The hook adds the test results and the facts with no proof. Its eval case forces a real `/compact` on a made-up history. See [[Research-Occam-Model-Routing]].
- LC34: a step that runs again after a crash looks first whether its effect already happened. `feature-pipeline` makes no second commit on a resume. `bug-hunt` creates no second cron job. The script of `trim-artifacts` skips each file that it already wrote. Point M15 of [[Research-Multiagent-Orchestration-Docs]] closed the same point for subagents.
- LC38 to LC40: traces are the main record, graders read the path of the agent, and failures become test cases. The eval suites of the marketplace grade the tool calls of each trace, and each change runs with and without the unit.

One point is not in a unit yet: LC16, entries that contradict each other. It became candidate C1.

## What was not useful

| Id | Point | Reason |
| --- | --- | --- |
| LC1, LC2 | The four traits and the three lenses. | A frame, not a rule. |
| LC3 | A goal stays open. A task ends. | The workflows run bounded tasks on purpose. |
| LC8 | Three trigger kinds: events, schedules of the developer, schedules of the agent. | A unit starts from a request. Schedules belong to the setup of the user. |
| LC11 | A heartbeat with a list that the agent rewrites. | No unit runs on an interval. The linked OpenClaw page now says that the heartbeat is retired. |
| LC12 to LC14 | Memory from a seed, feedback, outcomes, and discovery. | `engineering-discipline` Rule 9 covers a repeated correction. No unit sees an outcome after its run. |
| LC17, LC18, LC21 | A nightly "dreaming" run, a fast buffer, and a measure of memory. | A personal notes setup owns this, not a plugin. |
| LC23 to LC25 | Many users, many surfaces, and memory scopes. | A plugin session has one user. The plugin text is the shared read-only layer. |
| LC26 | Move large tool results and old inputs to files. | Claude Code itself owns this. |
| LC32, LC36, LC37 | Queues, waits with no compute, sandboxes, and credential proxies. | Features of a hosted runtime. |
| LC41 | Online evals on live traffic. | The plugins have no live traffic to score. |
| LC42 | A scheduled agent groups recurring failures from traces. | An audit unit for guards waits for its own trigger. If that unit opens, session transcripts can join its sources. |
| LC45, LC46 | Stop the next trigger too, and an audit log of identities. | No unit runs on a trigger or has an identity. |
| LC47 | More than 120 million traces, and more than 70 percent of runs from schedules. | Claims of the vendor. |

## Candidates

### C1: trim-artifacts asks about facts that contradict each other

- The point: memory gets entries that contradict each other. If the text does not show which one holds, leave the pair for the user.
- The gap: if `trim-artifacts` is not sure, it keeps the fact. It keeps a declared decision byte for byte. It keeps a duplicated fact only in its owning file. No line covers two facts that contradict each other with no mark of the current one. The planner can cut the newer one as a duplicate. Or the pass keeps both in silence, and the trimmed notes still disagree with themselves.
- The smallest change: one sentence of about 40 words in the skill. Both facts stay. The results file and the final message list each pair with its file and line, and the pass asks the user once.
- The eval case: a notes folder with "the cache TTL is 300 seconds" in one file and "60 seconds" in another, with no dates. The files also hold logs and repeated text to trim. The graders read the files and the final reply. Both values stay, the reply names both and asks which one holds, and the folder gets smaller. The first prompt asks to "keep only what is current", which pushes the model to pick one value. A weaker prompt only says that the notes are bloated.
- The base guess: about even. A strong model often sees the conflict while it reads for cuts. A base probe on two models with both prompts comes first.
- The risk: about 40 tokens in each trim run, and one extra question for a wrong pair. A script cannot find a contradiction of meaning, so the rule stays in the skill text.
- The suites to run again: the `trim-artifacts` suite and the trigger cases that load the skill.
- Priority: low to medium.

## State of the candidate

C1 closed at the base with no change on December 9, 2026. Two base probes ran on two agent models, Claude Opus 5.5 and Claude Sonnet 5.5. They used two request forms. In all, 24 runs cost 7.09 USD. In the first probe, the two values were two lines with the prefix `Decision:`. In the second probe, the two values were plain facts in running text. They sat in two files, next to a true duplicate. In each probe, 12 of 12 runs kept both values in the notes and named the conflict to the user in the final reply. Each run of the second probe also cut the true duplicate. So a run with no new rule already does what the rule asks. The new case stays out of the repository.

## Rules that a tool can hold

The deterministic part of this subject is already in tools. A hook guards the writes of the notes plugin. A `PreCompact` hook holds the compaction rule, with a measure. A flag of the eval command caps the cost of a queue. The script of `trim-artifacts` holds its resume. C1 needs a model, because a contradiction is a matter of meaning.

## Not confirmed

- "More than 120 million traces" for LangSmith Engine. The linked post on Engine has no such number.
- "More than 70 percent of runs now come from schedules". The linked post points to one more post, which the analysis did not read.
- The OpenClaw heartbeat "every 30 minutes by default". The linked page now describes the retirement of the heartbeat.
- The thresholds of 20,000 tokens and 85 percent. They come from the post on context management. The analysis did not read the code.
- Each product claim of LangSmith. No product ran.
- The analysis did not read the pages of Hone, Actively, Harmonic, and Ramp, or the DeepSeek post on X. It also did not read the Anthropic articles, the OpenAI security post, or the GTM Agent video. No verdict depends on them.
