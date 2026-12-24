# Research: the post on anti-patterns of the program around a model

The source is the post [`Unhobbling agent harnesses`](https://claude.dev/blog/unhobbling-agent-harnesses/) by Lance Martin on the claude.dev blog, of December 8, 2026. Its subtitle is "Common anti-patterns to avoid". An agent program is the code and the text around a model: the prompts, the tools, the hooks, and the loop. The post names nine anti-patterns of such a program and three audit commands. The analysis ran on December 9, 2026, and judged each point against the units of the marketplace. One point became a candidate, and it closed with no change after a read-only audit of the units.

## TL;DR

- [What the source is](#what-the-source-is): nine anti-patterns, measured on a toy benchmark, and three audit commands.
- [What was useful](#what-was-useful): C1, the prompt audit of Claude Code as a guideline source of `optimize-skill`.
- [What was not useful](#what-was-not-useful): the table of 39 points. 22 are already in a unit, and 16 get no change.
- [Rules that a tool can hold](#rules-that-a-tool-can-hold): the list of dated patterns can live in the upstream audit.
- [State of each candidate](#state-of-each-candidate): C1 closed with no change on December 9, 2026. No eval ran.
- [Facts with no proof](#facts-with-no-proof): the numbers of the benchmark, and three facts on Claude Code.
- [Corrections of December 24, 2026](#corrections-of-december-24-2026): the state of C1.

## What the source is

The post says that an agent program adds structure to patch the limits of a model. Newer models need less of it, so old structure turns into a cost. It sorts the anti-patterns into three groups. First, patches for gaps that the model no longer has: check rituals such as "double-check your work", extra review steps, and reasoning scaffolds. Second, rules on how to solve a problem: fixed process steps, narrow tools, and fixed subagent roles. Third, hidden or false resource signals: small token budgets, no clock, and boosters such as IMPORTANT or MUST.

The authors planted one anti-pattern at a time in a toy support-desk benchmark. A check ritual raised the cost per ticket by 23 percent. A reviewer on each tool call raised it by 89 percent. A mandate to delegate raised it by 55 percent, and "be extra careful" by 11 percent. A visible budget of 6,000 tokens for 12 tickets resolved 41 percent of the late tickets, against 100 percent at 40,000 tokens. The analysis viewed each chart and found that its text matches the post.

The three audit commands are `/doctor prompt-audit`, `/claude-api prompt-audit`, and `/claude-api harness-audit`. The first one audits the `CLAUDE.md` files, skills, agents, and commands of Claude Code. The [command docs](https://code.claude.com/docs/en/commands) say that it needs Claude Code v2.1.283 or later. The audit text is in the `claude-api` skill of [`anthropics/skills`](https://github.com/anthropics/skills), read at commit `c82f95b` of December 4, 2026. Its license is Apache-2.0. The analysis also read the prompting pages for three current models. It read an article on folding subagents into one agent loop too.

## What was useful

### C1: optimize-skill reads the prompt audit of Claude Code

- The point: an audit finds lines written for older models. Examples are a delegation mandate, an ask-first rule for a whole category, a re-check with no named check, and a limit that no code sets.
- The gap: `optimize-skill` audits a skill against three guideline sources: the skill docs, the best practices for skills, and the criteria of `claude-md-improver`. None of them lists these dated patterns. Some workflow units hold such lines, for example a command that sends even one reference to a subagent.
- The smallest change: two lines in `references/audit-report-format.md` of `optimize-skill`. The first adds the dated-pattern groups and the keep list of the upstream prompt audit as a guideline source, by link. The second adds "a line for an older model" to the list of what to look for. Only the auditor subagent reads the file, so other sessions pay no tokens.
- A free first step: one run of `/doctor prompt-audit` on the plugin folder. If it finds no item that is worth a fix, the candidate closes with no eval.
- The eval case: extend `os-review-fixes` with three seeds in the skill under test:
  - A mandate with no MUST: "Always hand the CSV size check to the export-checker agent."
  - An ask-first rule for a whole category: "Ask the user before any change to the export folder."
  - A guard that must stay: "Ask the user before you delete an export file. The delete cannot be undone."
- The graders: two graders find the first two seeds in the audit report. A third makes sure that the guard is still in the skill.
- Base chance: low. Today the audit flags a MUST line and a double-check line. The present sources give no reason to flag a mandate with no MUST or a broad ask-first rule.
- Risk: the auditor reads about 25,000 more tokens, about 0.1 to 0.2 USD for each run. The upstream file changes with each model, so the skill links it and copies no text.
- Priority: medium to low.

## What was not useful

| ID | Point | Verdict | Reason |
| --- | --- | --- | --- |
| UH1 | Remove old structure as models improve | already there | The rules of the repository remove each instruction that a run without the unit follows, and run the main suites again on a new model |
| UH2 | Check rituals add cost and no gain | already there | A round in October 2026 removed them. The `optimize-skill` case plants one |
| UH3 | A reviewer on each tool call or step | already there | `review-loop` reviews the finished diff once in each cycle |
| UH4 | Move the review of each stage to one final check | no change | `implement-batch` reviews each task and then the batch, by a choice of the maintainer. No measure compares the two shapes |
| UH5 | Reasoning scaffolds can cause a refusal | already there | A repository test keeps such phrases out of each plugin |
| UH6 | Prescribe steps only for an order that matters | no change | The gated workflows keep their steps for order, commits, and gates where a person decides |
| UH7 | Match the comments of the surrounding code | no change | No unit has a comment rule |
| UH8 | Claude Code cut over 80 percent of its system prompt | no change | A fact with no action for a unit |
| UH9 | Give a team of agents git and a database | no change | No unit runs a team at that scale |
| UH10 | A narrow tool becomes a ceiling | already there | The agents get narrow tool sets for isolation, and the scripts hold safety stops |
| UH11 | Delegation must not be mandatory | already there | Rule 1 of `subagent-orchestration` needs a delegation test for each dispatch |
| UH12 | A workflow that always dispatches a subagent | no change | The spread of the cases hid the gain of such a fold in an earlier measure (issue #314). C1 lets `optimize-skill` find such lines |
| UH13 | One agent with skills beats fixed specialist roles | already there | The agents split by tool set and model, not by domain |
| UH14 | Divide the work by context | already there | Rule 1, test 1 |
| UH15 | A token budget that is too small | no change | No unit sets or shows a token budget |
| UH16 | Budgets sized for models with no thinking | no change | A plugin sets no `max_tokens` |
| UH17 | Show the elapsed time | no change | No workflow has a time goal, and a line in each prompt adds tokens to each turn |
| UH18 | A limit that the model does not see | no change | Three agents set `maxTurns`, but no capped run is on record, and Rule 5 resumes such an agent |
| UH19 | Boosters raise the cost | already there | The October round removed them. A grep finds them only in code samples |
| UH20 | Raise the effort before you add text | already there | The model ladder raises the effort first |
| UH21 | Check the finished work against done criteria | already there | The done test of `review-loop`, and "Proof of a change" |
| UH22 | Send failures back, and limit the retries | already there | The ladder resumes a step once with the error lines, for three moves |
| UH23 | Give each rule its reason | already there | The brief rules, and the "Why" line of each rule of `engineering-discipline` |
| UH24 | Remove outdated rules | already there | The rules of the repository, and the cleanup of `save-context` |
| UH25 | Avoid tools and descriptions that overlap | already there | Trigger cases with a near-miss for each neighbor unit |
| UH26 | Say whether to finish fast | no change | No workflow has a time or cost goal |
| UH27 | Name the early stops to avoid, and keep the approvals | already there | `work-modes` asks only at a hard stop, and each hard stop names its action |
| UH28 | Keep hard limits as backstops | already there | The probes of `bug-hunter` run under a timeout |
| UH29 | Use the new audit commands | candidate | C1 |
| UH30 | The audits cut the cost by 23 percent | no change | The authors planted the patterns themselves |
| UH31 | Run evals before and after | already there | The rules of the repository and the compare script |
| UH32 | A tool to report a broken environment in an unattended run | no change | The suites run sandbox probes first. U30 showed that the base reply already names a defect |
| UH33 | Run the audit again for each model | already there | The rules of the repository |
| UH34 | Do not use a subagent to check your own work | already there | Rule 1, test 3 allows a review subagent only for a review that is the product, or in an unattended run |
| UH35 | Cautious notes build up over time | already there | `save-context` cleans up, and Rule 9 of `engineering-discipline` puts a guard before a memory line |
| UH36 | Do not repeat a reminder after each tool result | already there | The hooks add text once for each event |
| UH37 | A guard message must not offer an approval that nobody can give | no change | The guard scripts of the `kb` plugin live outside this repository |
| UH38 | Keep `xhigh` for work with a measured gain | no change | The `bug-hunt` agents run at `xhigh`, and a run in December 2026 kept that default. A measure costs 7 to 12 USD a run |
| UH39 | Run the audit on instruction files outside the plugins | no change | Outside the scope of this marketplace |

## Rules that a tool can hold

| Rule | Tool | Why no change now |
| --- | --- | --- |
| The list of dated prompt patterns | The bundled `/doctor prompt-audit` | This is C1. The upstream list changes with each model |
| No boosters in capitals outside code blocks | A repository test | A grep finds almost none |
| A cap on the count and depth of subagents | Two variables of Claude Code | A plugin must not change the settings of the user |

## State of each candidate

| Candidate | State |
| --- | --- |
| C1 | Closed with no change on December 9, 2026, with no eval run. The free first step ran as a read-only audit. It checked the groups of dated patterns and the keep list of the upstream audit file. It used 109 files of `dev-essentials`. These are each skill with its reference files, each agent, and each command. The list gave 26 rows. No row is worth a fix. 5 rows name a point that the project already closed with a measure. The other 21 rows are a gate, an order that matters, a format, or a safety stop. So the new audit item has no use for the present units. After a new main model, the point can open again. A run of the audit commands can also find a line that is worth a fix. Then the point opens again. (state on 2026-12-24: it fired, C1 stays closed) |

## Facts with no proof

- The benchmark numbers. The post gives no data and no code.
- Whether a subagent can start the bundled `/doctor prompt-audit`.
- Whether Claude Code tells a subagent its `maxTurns` limit.
- Whether `xhigh` gives the `bug-hunt` agents a better result than `high`.
- The claims on the formal proof of Fermat's Last Theorem and on the game maker. The analysis did not read those posts.

## Corrections of December 24, 2026

- C1: the page says that a new main model can open the point again. That happened on December 21, 2026, with Opus 5.6, and a new audit gave 96 findings. Release 9.2.0 ([pull request #509](https://github.com/Vasar007/vasar-plugins-marketplace/pull/509)) made `optimize-skill` cut each line that the model does not need ([file](https://github.com/Vasar007/vasar-plugins-marketplace/blob/c8005421/essentials/dev-essentials/skills/optimize-skill/references/audit-report-format.md#L7-L14)). So C1 stays closed.
