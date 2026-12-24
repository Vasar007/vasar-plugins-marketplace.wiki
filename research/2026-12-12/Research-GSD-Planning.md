# How GSD Core reviews plans for parallel work

## Summary

- [Source](#source). The original project points to GSD Core. The release tag matches npm.
- [Point table](#point-table). Of 62 points, 24 match existing behavior and 37 need no change.
- [Candidates](#candidates). Test one question about a shared resource in `audit-plan` (state on 2026-12-24: tested, no change).
- [Installation](#installation). Keep the current tools. A direct installation has no proven gain.
- [Limits](#limits). The comparison covers source text and code. Neither client ran GSD.
- [Corrections of December 24, 2026](#corrections-of-december-24-2026). The audit ran after the review.

## Source

The [archived project](https://github.com/gsd-build/get-shit-done/blob/bdcaab2c752d9a33a1a1ca9acf3a3c81fb991815/README.md) names [Open GSD](https://github.com/open-gsd/gsd-core) as its successor.
The two repository addresses returned distinct projects. GitHub marked the first as archived and the second as active on December 12, 2026.
The second project used `next` as its default branch.
I read the [release](https://github.com/open-gsd/gsd-core/releases/tag/v1.25.0) at `5365a9354b15c454167748b730aa17e7079d4d76`.
The [npm record](https://registry.npmjs.org/@opengsd%2fgsd-core/1.25.0) gives the same commit.
The [MIT license](https://github.com/open-gsd/gsd-core/blob/5365a9354b15c454167748b730aa17e7079d4d76/LICENSE) permits reuse and changes.
Keep the 2026 Open GSD copyright and permission notice in copies and substantial excerpts.

GSD records a goal, asks about the design and turns decisions into tasks.
A wave is a set of plans that can run together.
The [planner guide](https://github.com/open-gsd/gsd-core/blob/5365a9354b15c454167748b730aa17e7079d4d76/gsd-core/references/planner-coupling.md) covers shared resources.
The [plan reviewer](https://github.com/open-gsd/gsd-core/blob/5365a9354b15c454167748b730aa17e7079d4d76/agents/gsd-plan-checker.md#L214-L242) reports a possible conflict as advice.
The guide cites the plan schema and issues #3724 and #1954. The prerequisite guide also cites *The Pragmatic Programmer*, topic 23.

## Point table

GSD line numbers use `C` for `agents/gsd-plan-checker.md`.
Under `gsd-core/workflows/`, `S`, `P` and `E` mean `spec-phase.md`, `plan-phase.md` and `execute-phase.md`.
Other file names use the same release. The [marketplace tree](https://github.com/Vasar007/vasar-plugins-marketplace/tree/7d901666ac70ecc26060c3124479aa1d9cded266/essentials/dev-essentials) supplies each local line.

| Key | Path under `essentials/dev-essentials/` |
| --- | --- |
| A | `commands/audit-plan.md` |
| I | `commands/implement.md` |
| D | `skills/decision-interview/SKILL.md` |
| R | `skills/feature-pipeline/stages/requirements.md` |
| S2 | `skills/feature-pipeline/stages/spec.md` |
| B | `skills/feature-pipeline/stages/implementation.md` |
| F | `skills/feature-pipeline/references/checkpoint-protocol.md` |

| Point | Verdict | Place or reason |
| --- | --- | --- |
| Separate goals from design choices (S1–6). | already there | `R:199`, `S2:100,135` |
| Scout current code before questions (S97–115). | already there | `R:65–85` |
| Ask about minimum scope (S33–41). | already there | `R:132–135` |
| Rotate roles on a fixed schedule (S25–52). | no change | No evidence that the order improves answers. |
| Weight four clarity scores (S8–23). | no change | `S2:83–92` already has a stop rule. No local calibration supports replacement. |
| Continue with assumptions at the round limit (S172–178,507). | no change | A limit cannot settle a critical decision. |
| Test for empty inputs to the edge analysis (S260–281). | no change | The marketplace takes plain plans. No such input format. |
| Reject a broken classification result (S284–323). | no change | The same engine adds a dependency. |
| Distinguish a forbidden result from a normal error (S384–414). | no change | `R:194–211` covers scope. No missed prohibition in the plans read. |
| Separate human judgments from testable bans (S414–430). | no change | Useful for a custom policy. No local need for its descriptor format. |
| Describe current and target behavior (S480–491). | already there | `R:173–211` |
| Demand a testable outcome (S499–507). | already there | `A:25`, `R:250` |
| Commit plans by default (S511–517, planning-config.md:40). | no change | `I:79` explicitly excludes working notes. |
| Keep settled choices out of new interviews (discuss-phase skill). | already there | `D:29–32` |
| Resolve open questions before execution (C596–636). | already there | `S2:100–102,313` |
| Read prior decisions and distinguish discretion (C68–80). | already there | `D:29–33,53–54` |
| Carry review changes into an executable plan (C81–87). | no change | `I:105–106` handles revisions. The pipeline reads feedback separately in `B:48`. |
| Work backward from the goal to tasks (C93–105). | already there | `S2:309–313` |
| Map each requirement to work (C120–148). | already there | `S2:310–311` |
| Require an ID in each plan header (C120–148). | no change | `I:47–52` accepts plain lists. A new format breaks that use. |
| Name files, work, tests and outcomes (C149–182). | already there | `S2:135–171,230–248` |
| Detect wrong dependency order and cycles (C183–213). | already there | `A:33`, `S2:312` |
| Find a shared resource across parallel tasks with distinct files (C214–242). | candidate | `A:28,33`. Test a hidden writer and both safe controls. (state on 2026-12-24: it passed, no change) |
| Trace the link from a new part to its caller (C256–290). | already there | `S2:70,163` |
| Block on fixed task or file counts (C291–339). | no change | No evidence for these cutoffs here. |
| Compare token estimates with local history (C295–312). | no change | No matching record of tokens per plan here. |
| State a result a user can see (C340–369). | already there | `S2:211,232–244` |
| Record proposed exclusions in the plan (C370–416). | already there | `R:194–197`, `S2:302–303` |
| Find a task that silently cuts an accepted goal (C417–462). | no change | `A:31` covers contradictions. No separate miss in the sample. |
| Compare each task with a map of system layers (C463–512). | no change | No required map in a plain plan. |
| Record what makes a test fail (C520–525). | no change | `A:25` covers testability. Presence alone misses a test that runs nothing. |
| Parse each test command without execution (C526–530). | no change | A general parser needs a language and runtime. No recurring failure found. |
| Compare inputs and outputs across documents (C531–549). | already there | `A:31,38,47–50` |
| Read one named client file for rules (C550–595). | no change | Keep the project file order in `AGENTS.md`. |
| Compare plans with existing patterns (C636–680). | already there | `A:42`, `I:71` |
| Catch an error hidden by a fallback value (C681–698). | no change | A narrow shell pattern needs a real local plan defect. |
| Resolve paths before a test runs (C699–703). | already there | `A:47–50` |
| Use live evidence to resolve an old claim (C704–721). | already there | `A:47–56` |
| Treat unreadable evidence separately from failure (C770–784). | no change | No plan parser here. `A:56` requires evidence. |
| Separate an outcome from one suggested fix (C912–936). | already there | `A:58–71` |
| Keep advice from blocking a run (C894–904). | already there | `A:60–70` |
| Allow a separate receipt file (C958–970). | no change | `A:75` only reports findings. |
| Detect a change to context before reuse (P311–348). | no change | `A:47–50` reads live code. File age alone cannot prove conflict. |
| Start with a working slice through all layers (gsd-planner.md:254). | no change | `S2:135,171` groups by file. No measured gain for a change. |
| Repeat the plan audit after feedback (P1117–1136). | no change | `A:75` forbids edits. Revisions belong to the author. |
| Count decisions in named sections (P1353–1417). | no change | No shared decision syntax. A mention can still hide a cut. |
| Keep blocked work separate from completed work (E349–380). | already there | `I:74,94–96` |
| Resume at the missing proof step (E381–395). | no change | `F:88–98` covers pending stages and the build. |
| Propagate a stop through declared dependencies (plan-dependency-graph.cts:1–35). | no change | `I:61–65` takes selected sections. No graph or observed bypass. |
| Split work by exact path match (file-overlap-partitioner.cts:2–45). | no change | A path match misses the shared index in the example below. |
| Claim one handoff by rename (resume-work skill). | no change | No duplicate claim found in the prior runs. |
| Track outstanding jobs before retry (resume-project.md:157–169). | no change | No outside job queue in `I:47–89`. |
| Offer a user acceptance session (verify-work skill). | no change | This optional route adds a manual step to unattended work. |
| Reject a short replacement of a large plan (gsd-write-guard.js:3–12). | no change | Length also drops on a valid trim. No threshold here. |
| Filter a branch to remove planning commits (planning-config.md:41). | no change | `I:79` keeps the working files out of commits. |
| Give the spec to an implementation agent (execute-phase skill). | already there | `B:20–31` |
| Load context for each worker (execute-phase skill). | already there | `B:27–44` |
| Discard a stale result on resume (E381–395). | no change | `F:100–109` stops on a changed commit. No proof for a new cache. |
| Reject a pass that also lists blockers (P1117–1126). | no change | The marketplace needs no parser for GSD replies. |
| Give each role a separate handoff (resume-work skill). | no change | `F:48–54` separates tasks. No need for a second store. |
| Test explicit prerequisites before work (gsd-executor.md:116–118). | no change | `B:54–65` covers files and migrations. No failed external setup in the sample. |
| Defer code existence to a later agent (C1049). | no change | `A:47–56` needs code evidence now. A direct replacement loses this step. |

## Candidates

### Find a shared resource in parallel plans

Start with a read-only audit of the same plans on the current version (state on 2026-12-24: it ran).
`A:28,33` asks about independence and order. It gives no example where two jobs act on one resource through different files.
Try one question after line 33. Can parallel tasks on different files change state that one of them needs?
Report the pair, the resource and the order that can fail. Exclude two readers and independent copies.
Apply this test only to plans that permit concurrent work. Exclude a declared order. A lock can force a wait without a data race. If the schedule needs simultaneous progress, report the wait.

Use two plans and one local helper. One plan tests a report. The other tests a search field.
Each plan uses a different module. Both call one helper and reach the same empty index through different names.
On a cold start each reads a missing key and then inserts that unique key.
Both can read before either writes. The second insert then fails.
Include two controls in the same fixture. Two readers share a built index. Two writers use separate indexes.
The audit must name both writers and the shared index, cite the helper line and show a failure order.
It must leave both controls alone and change no files. Reject a generic warning about parallel work.
Accept a single initialization step or separate index names as examples of a fix.

I modeled each job as a read followed by a conditional insert.
Of six possible orders, four let both jobs see the missing key. Only the two serial orders avoid the duplicate.
Both controls avoid duplicates in all six orders.
This tests the example. It gives no score for an agent.

## Installation

The [runtime guide](https://github.com/open-gsd/gsd-core/blob/5365a9354b15c454167748b730aa17e7079d4d76/docs/how-to/install-on-your-runtime.md) describes separate client paths.
Claude Code gets a plugin and needs the GSD runtime. Its [hook file](https://github.com/open-gsd/gsd-core/blob/5365a9354b15c454167748b730aa17e7079d4d76/hooks/hooks.json) adds session and tool events under the [Claude plugin rules](https://code.claude.com/docs/en/plugins/manifest-reference).
The Codex installer writes skills, agent files and runtime options. It documents an update hook without the Claude context monitor.
See the [Codex agent format](https://developers.openai.com/codex/subagents/). Client parity remains untested.

The [package](https://github.com/open-gsd/gsd-core/blob/5365a9354b15c454167748b730aa17e7079d4d76/package.json#L75-L82) requires Node 24 or later and npm 10 or later. It lists the Claude Agent SDK and `ws`.
A full install adds code that can run at session start. The planning workflow can write and commit project files.
The plan skill and its workflow contain 642 and 12,399 words. The local audit has 530 words.
These file counts measure text size. They do not measure context use or cost per call.
The GSD reviewer expects phase files and a runtime. It also leaves code existence to a later agent at C1049.
A copy needs an adapter and updates after schema changes. A new skill duplicates the audit.
If the trial shows a gain, prefer the small extension.

For an installation trial, compare the current audit, the extension and the pinned reviewer on each client separately.
Keep the model, repository, task facts, controls, read access and grader fixed. Give GSD equivalent phase metadata without a hint.
Record preparation time, extra grants, writes, context, elapsed time and errors.
If the audit needs project writes, reject the installation.
Require a repeatable gain over both local options without false alarms or lost code references.
No evidence yet justifies the extra maintenance.

## Limits

I read the release files in a shallow clone. I ran no outside code and no model tests.
I read the main entries for `spec-phase`, `discuss-phase`, `plan-phase`, `execute-phase`, `resume-work` and `verify-work`.
I sampled their larger workflows, the other agents, hooks, scripts and tests. I used descriptions for the other skills and names for command pairs.
I did not inspect every adapter, fixture, translation, integration, optional feature or release asset.
The tests in `tests/text-contracts.batch12.test.cjs:502–525` cover changes to the instructions.
They do not measure how often a model finds this defect.
I read `gsd-plan-checker` and `planner-coupling.md`. The verdicts describe the written methods. I did not reproduce claims about accuracy, token savings or other projects.

## Corrections of December 24, 2026

- The interview: only `--auto` continues with assumptions at the round limit. Without it, the workflow asks the user. See [spec-phase](https://github.com/open-gsd/gsd-core/blob/5365a9354b15c454167748b730aa17e7079d4d76/gsd-core/workflows/spec-phase.md#L173-L178). The verdict stays.
- The candidate: the page shows the test as open. It ran on December 13, 2026. The current `audit-plan` command found the shared write in all four reviews of parallel jobs, and none reported a race in a safe pair. So the command stays as it is. See [[Research-Run-Report]], section Plan audits.
- Limits: the page says that no model tests ran. The test above came after the review. No installation of GSD ran.
