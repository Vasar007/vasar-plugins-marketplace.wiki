# Research: a rule file for coding agents and a skill for short replies

The sources are two repositories. The analysis ran on December 9, 2026, and judged each point against the units of `dev-essentials` and against the outside plugin `simple-english`.

- [`multica-ai/andrej-karpathy-skills`](https://github.com/multica-ai/andrej-karpathy-skills), commit `2c60614` of April 20, 2026. It is one rule text of four principles for a coding agent, in three copies: a `CLAUDE.md` file, a skill, and a Cursor rule. It cites a post by Andrej Karpathy on the mistakes of coding agents.
- [`JuliusBrussee/caveman`](https://github.com/JuliusBrussee/caveman), commit `c5fea1e` of December 8, 2026, plugin version 5.1.0. Its core is a skill that makes the replies of an agent short. Around it, the repository grew into a large product: a proxy, an engine, SDKs, and a CLI that shrink the input of an agent.

No point became a candidate for the marketplace.

## TL;DR

- [What the sources are](#what-the-sources-are): a short rule file with no measure, and a reply skill with an honest measure.
- [What was useful](#what-was-useful): the measure of caveman. A one-line request for short answers gives most of the gain.
- [What was not useful](#what-was-not-useful): the table of 43 points. 24 are already in a unit, and 19 get no change.
- [The idea for simple-english](#the-idea-for-simple-english): a hook that gives the writing rules to each subagent. It fails its cost test.
- [Licenses](#licenses): no license file in the rule repository, and Apache-2.0 for caveman.
- [State of each candidate](#state-of-each-candidate): no candidate, so no change shipped.
- [Not confirmed](#not-confirmed): the outside A/B runs and each base guess.
- [Corrections of December 24, 2026](#corrections-of-december-24-2026): the input cost of caveman.

## What the sources are

The rule file has four principles: think before coding, simplicity first, surgical changes, and goal-driven execution. Each principle has four to six short rules, for example "no abstractions for single-use code" and "every changed line traces to the request". The repository gives no data for its effect. Its README lists only the signs that the rules work.

The caveman skill has nine rules. The reply starts with the answer, and it has no greeting and no recap. Articles are optional. ASD-STE100 is the floor, so a sentence has at most 20 words. Code, commands, paths, and errors stay verbatim. A tool run gets one status line for each phase. A security warning and an irreversible step get full sentences. The skill has three levels: `caveman`, `ultracave` with fragments, and `megacave` in Classical Chinese. Plugin hooks inject the active level at the start of a session, after a compaction, and into each subagent.

The page [[Research-Video-Five-Skill-Repos]] judged caveman from its README only. It closed the voice (GR10) and the proxy (GR11). This analysis cloned the repository and read the eval data behind those claims. Both closures stay. The page [[Research-Occam-Model-Routing]] covers cost by the choice of a model, so the "Auto" routing of caveman gets no new point here.

## What was useful

The measure of caveman is the most useful part, because it is honest about its own limits. The eval runs ten dev questions on `claude-opus-5-5`, once for each of three arms:

| Arm | System prompt |
| --- | --- |
| Baseline | none |
| Terse | `Answer concisely.` |
| Skill | `Answer concisely.` plus the skill |

The source reports the median output reduction against the terse arm: 3 percent for `caveman` and 35 percent for `ultracave`. A recount of the committed outputs by characters gives the same picture. The terse arm alone is 38 percent shorter than the baseline. The skill adds 6 percent, and `ultracave` adds 39 percent. The rules also cost about 1,160 input tokens in each call. (corrected on 2026-12-24, see below)

The source also cites outside A/B runs. In them, the output of an agent is a small part of its bill. Input and cache reads are most of it. So a reply style cuts the bill very little. The marketplace already keeps the main context small. If the later steps need only a short result, a subagent gets the task. The agents return short, fixed report forms.

## What was not useful

Each point is already in a unit or clashes with a design choice of a unit. Else it has no measured failure of a run with no rule. Paths are in `essentials/dev-essentials/`.

| Id | Point | Verdict | Reason |
| --- | --- | --- | --- |
| KC1 | State each assumption. If uncertain, ask. | no change | A question on a simple step costs the user time. The critical part is KC2. |
| KC2 | Name the readings of an unclear request. | already there | `engineering-discipline` Rule 2 asks on an A-or-B decision that nothing names. |
| KC3 | If a simpler approach exists, say so. | already there | `engineering-discipline` Rule 6 reports an overblown shape first, with a simpler shape. |
| KC4 | If something is unclear, stop and ask. | already there | `engineering-discipline` Rule 2, and the requirements stage of `feature-pipeline`. |
| KC5 | No features or abstractions beyond the request. | already there | The spec stage of `feature-pipeline`, and the `/simplify` pass of `implement-task`. |
| KC6 | No error handling for a case that cannot happen. | no change | No run showed this habit. The `/simplify` pass looks for such code. |
| KC7 | Rewrite 200 lines that fit in 50. | already there | `engineering-discipline` Rule 6. |
| KC8 | Touch only what the request needs. Keep existing comments. | already there | The implementation stage of `feature-pipeline`, and the scope of the `/simplify` pass. |
| KC9 | Match the existing style. | already there | The fix plan of `review-loop` follows the code that already solves the same case. |
| KC10 | Name unrelated dead code, but do not delete it. | already there | `engineering-discipline` Rule 1 sends an out-of-scope fix to the user. |
| KC11 | Prove a bug with a failing test first. | already there | `engineering-discipline` Rule 8. |
| KC12 | Give each step of a plan its own test. | already there | Each brief of `subagent-orchestration` names the commands that prove the work. |
| KC13 | Three copies of one text, kept the same by hand. | no change | Nothing to adopt. |
| KC14 | Answer first, with no opener and no closer. | already there | `simple-english` has the rule, and its `Stop` hook flags openers and closers. |
| KC15 | Drop articles, and use fragments. | no change | It clashes with the complete grammar of `simple-english`. GR10 closed it. |
| KC16 | ASD-STE100 as the floor. | already there | `simple-english` uses the same standard. |
| KC17 | Code and errors verbatim, and every negation kept. | already there | The reply rules of `simple-english`. |
| KC18 | Show changed lines, not the whole file. | no change | No run showed whole files in chat. |
| KC19 | One status line for each phase of a tool run. | already there | The run format of `subagent-orchestration` and `review-loop`. |
| KC20 | Keep the language of the user. | already there | `bug-hunt` writes its final report in the language of the request. |
| KC21 | Full sentences for warnings and questions. | already there | `simple-english` writes full sentences in every case. |
| KC22 | Delete an announcing first line and a recap. | already there | The self-test and the `Stop` hook of `simple-english`. |
| KC23 | Three levels, one in Classical Chinese. | no change | A style option with no use for the maintainer. |
| KC24 | The three-arm measure. | no change | A one-line request gives most of the gain. |
| KC25 | Output is a small part of the bill. | no change | The marketplace already keeps the main context small. |
| KC26 | The rules add input tokens to each call. | no change | The reason for no always-on reply style in the marketplace. |
| KC27 | A start hook injects the rules again after a compaction. | already there | The start hook of `simple-english` has no matcher, so it runs after a compaction too. |
| KC28 | A `SubagentStart` hook gives the rules to each subagent. | no change | See [the idea for simple-english](#the-idea-for-simple-english). |
| KC29 | Headless runs start with the style off. | no change | The marketplace evals load a stand-in of `simple-english` on purpose. |
| KC30 | A reminder in each prompt. | no change | Tokens in every prompt. The occam page closed the same idea. |
| KC31 | One line for each review finding. | no change | The triage of `review-loop` needs the conclusion and the fix plan of each finding. |
| KC32 | Short Conventional Commits with no AI trailer. | no change | No unit writes commit messages. |
| KC33 | A fixed short report form for each subagent. | already there | `code-locator`, `test-runner`, and the agents of `bug-hunt` have one. |
| KC34 | Test an absence claim of a subagent once. | already there | `engineering-discipline` Rule 5 asks for a direct read before a deciding claim. |
| KC35 | No hook keywords in a brief. | no change | No hook of the marketplace reacts to the words of a prompt. |
| KC36 | A cheap explorer that cites only the lines that it read. | already there | `code-locator` on Haiku. |
| KC37 | Six small workflow skills, such as a safe refactor. | already there | `engineering-discipline` Rules 5, 7, and 8, and the status form of `test-runner`. |
| KC38 | Rewrite memory files in short form. | no change | It clashes with complete grammar. `trim-artifacts` cuts history instead. |
| KC39 | A script makes sure that code, URLs, and numbers survive a rewrite. | no change | The script of `trim-artifacts` tests ids and protected blocks. A test on every URL flags each correct cut. |
| KC40 | Call a saving unknown without a measured comparison. | no change | No unit reports a saving. |
| KC41 | Each regex grader has a known good and a known bad answer. | already there | The unit tests of the eval cases. |
| KC42 | Each eval arm runs with no installed plugins. | already there | Each case loads only its stand-in plugins. |
| KC43 | The proxy, the engine, and the routing. | no change | Tools, not units. Earlier work settled the proxy and the routing. |

Several rules of the sources can live in a tool and cost no tokens in each session. The `Stop` hook of `simple-english` already flags openers and closers (KC14, KC22). The caveman validator script tests that code, URLs, and numbers survive a rewrite (KC39). The marketplace runs unit tests of its regex graders (KC41).

## The idea for simple-english

This idea is for the repository `AminBlg/SimpleEnglish`, not for the marketplace. The start hook of `simple-english` reaches only the main conversation. So a subagent that writes a document does not get the writing rules from the hook. The Claude Code docs confirm that a `SubagentStart` hook can add context. Such a hook can give each subagent the same rule block.

It is not a candidate. The block can hold up to 9,500 characters, and the hook gives it to every subagent, also to a search agent that writes no text. The marketplace agents keep their context small on purpose. The `PostToolUse` linter of `simple-english` also fires for a write in a subagent, so a subagent already gets each hit after its write. The maintainer decided on no change. Open the idea again only after a run shows a subagent document that the linter misses.

## Licenses

The rule repository has no license file, and GitHub reports no license. Its README and its manifests say "MIT", but no copyright line exists. The ideas are free to use. The marketplace can write its own text, but it copies no text of the rule file until the author adds a license file.

caveman is Apache-2.0 since release 3.0.0. A file keeps the MIT text that covered the skill parts before that release. Apache-2.0 allows a copy into an MIT repository with three conditions. The copy keeps the Apache license text and the `NOTICE` attributions, and it marks each change. The name "Caveman" is a trademark, so no unit can carry that name. No copy was proposed.

## State of each candidate

No candidate for the marketplace, so no change shipped and no eval ran. The idea for `simple-english` stays closed until a run shows a subagent document that the linter misses.

## Not confirmed

- The outside A/B runs that caveman cites, for example a 44 percent cut of output with no change of the total cost. The analysis read only the summary of the source.
- The numbers of the caveman proxy. The analysis did not read its benchmarks.
- Any effect of the rule file. The repository has no data.
- The token counts of the caveman snapshot. The recount used characters, because the analysis ran no code of the source.
- Each guess about a run with no rule, for example KC6 and KC18. No eval ran.

## Corrections of December 24, 2026

- Input cost: the page gave about 1,160 input tokens in each call as a fact. The README of caveman gives the figure with no method. Its file `docs/HONEST-NUMBERS.md`, at the same commit `c5fea1e`, says that the input cost of the skill is "Not measured yet".
