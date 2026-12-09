# Research: four scanners for the marks of AI work in code

The sources are four MIT repositories with fixed rules for the marks of AI work in code. The maintainer named [`flamehaven01/AI-SLOP-Detector`](https://github.com/flamehaven01/AI-SLOP-Detector) (commit `28d9d6f` of December 8, 2026) and [`scanaislop/aislop`](https://github.com/scanaislop/aislop) (commit `123499f` of December 9, 2026). The GitHub topic page `ai-slop-detector` gave two more: [`mgiovani/stopslop`](https://github.com/mgiovani/stopslop) (commit `2278d48` of October 25, 2026) and [`RunTimeAdmin/tellsweep`](https://github.com/RunTimeAdmin/tellsweep) (commit `35780bc` of December 8, 2026). The analysis ran on December 9, 2026. It read the rule code of each scanner and judged each rule against the units of `dev-essentials`. No scanner ran. One low candidate came out of it, and the maintainer decided to ship it. It went out together with Rule 9 in pull request [#439](https://github.com/Vasar007/vasar-plugins-marketplace/pull/439), release [v7.24.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.24.0).

## TL;DR

- [What the sources are](#what-the-sources-are): four static scanners. Two of them cover C#.
- [Point table](#point-table): 24 points, SC1 to SC24. 1 shipped, 10 already there, 13 with no change.
- [What was useful](#what-was-useful): C1, a script for the grep list of Rule 3 of `engineering-discipline`. It shipped.
- [What shipped](#what-shipped): the script, its tests, and the two patterns that did not join.
- [What was not useful](#what-was-not-useful): most rules are already in the skills, belong to the compiler and the analyzers, or met no real case.
- [Rules that a script can hold](#rules-that-a-script-can-hold): the answer to the question of which rule a script can hold.
- [Not confirmed](#not-confirmed).

## What the sources are

Each scanner reads code with no run and matches fixed rules:

- AI-SLOP-Detector is a Python tool with 34 patterns for Python and a few rules for JavaScript, Go, and Rust. Each file gets a score from 0 to 100. Its best rule finds a catch-all handler that returns the same value as the success path. Its `prove` step says that a warning that goes away by a suppression or by a deleted function is not a fix.
- aislop is a TypeScript tool with about 60 rules, 14 of them for C# and C++. Its `meta-comment` rule finds plan references and before-and-after narration in comments. It also installs a Claude Code hook that runs after each edit.
- stopslop is a Rust tool with 57 rules for code and prose. It measures a hit rate for each rule on human code from before 2020.
- tellsweep is a JavaScript tool with short regex rules for comments, docs, and agent files. It counts its false alarms on 21 releases from before 2022.

Each license file is MIT. If a copy keeps the copyright line and the license text, MIT allows it in the marketplace. C1 needs no copy, because it uses its own patterns with a credit line. tellsweep also ships one Apache-2.0 license for its site rules, and no point here uses them.

Today the code of the maintainer is mostly C#, then C++, Python, PowerShell, and F#. Other languages can come later. A script that reads only TypeScript or only the Python syntax tree does not fit. A regex over comment lines fits each of these languages. A search of the code of the maintainer found no elided code, no chat text, no plan references, and no home folder paths in comments.

## Point table

`ED` is the skill `engineering-discipline` of `dev-essentials`.

| Id | Point of the sources | Script | Verdict | Reason |
| --- | --- | --- | --- | --- |
| SC1 | An empty or stub body | Yes, but a deliberate stub needs a reviewer | no change | A needed stub fails the build or the tests, and ED Rule 1 owns that failure. |
| SC2 | A comment that says that the code is a stand-in or a demo | Yes | no change | No hit in the code of the maintainer. |
| SC3 | A comment in place of elided code, such as "rest unchanged" | Yes | no change | No hit. The pattern did not join C1, because it gives false hits in this repository. |
| SC4 | A chat opener, a sign-off, or an AI credit in code | Yes | no change | The agent writes files with tools, not by a paste of a chat reply. |
| SC5 | Plan and task references in comments, such as "step 3 of the plan" | Yes | shipped (C1) | ED Rule 3 bans such references and asked for a grep by hand. The script now holds the list. The extra plan pattern did not join. |
| SC6 | Comments that narrate a change, and change labels such as `FIX:` | Labels yes | already there | `create-documentation` Rule 1 covers docs and code comments. |
| SC7 | A comment that restates the code | No | no change | A judgment. stopslop reports it in 8 percent of human CPython files. |
| SC8 | A comment that runs long | Yes, as a count | no change | stopslop reports it in 30 percent of human CPython files. The marketplace sets no comment limit. |
| SC9 | TODO and FIXME comments | Yes | no change | A TODO with an issue link is fine, and ED Rule 6 asks for one. |
| SC10 | A swallowed error: an empty catch or a catch that only logs | Only for an empty catch-all | already there | ED Rule 4, the bug hunter, and the reviewer brief cover it. A narrow typed catch is a decision. |
| SC11 | A failure reported as success | No for C# | already there | ED Rules 2 and 4. The sources hold it only for Python and JavaScript. |
| SC12 | Dead code, unused imports, variables, and parameters | Yes, in the compiler | no change | The C# compiler and analyzers give it. |
| SC13 | A lint or type suppression with no reason | Yes | already there | ED Rule 6. The earlier point TS54 closed it. |
| SC14 | A phantom or look-alike package import | Partly | already there | The security stage of `feature-pipeline` and its eval case. |
| SC15 | Overblown code: long functions, deep nesting, clones, thin wrappers | Yes, as thresholds | already there | ED Rule 6. The clean code research closed the complexity tools. |
| SC16 | Debug output left in code | Yes | no change | The tools of the maintainer print on purpose. |
| SC17 | A test that cannot fail | Yes | already there | ED Rule 8 and the Tests rule of the reviewer brief. |
| SC18 | Placeholder values and secrets | Yes | already there | The security stage of `feature-pipeline`. |
| SC19 | C# rules such as `async void` and blocking on a task | Yes | no change | General .NET rules for the analyzers, not marks of AI work. |
| SC20 | Session reports, local agent files, and home folder paths in the repository | Yes | already there | The notes folder rule keeps the notes out of the repository. |
| SC21 | Invisible characters and broad permissions in agent files | Yes | no change | No hit in the units of the marketplace. The trigger is an imported unit. |
| SC22 | A warning gone by a suppression or a deleted function is no fix | Partly | already there | ED Rules 1, 4, and 6, and the fix rules of `review-loop`. |
| SC23 | One score for a file or a repository | Yes | no change | A score does not decide a finding. The reviewers report findings with a failure scenario. |
| SC24 | A hook after each edit, and a stop hook on a score drop | Yes | no change | `doc-styles` already runs a lint hook after each edit. |

## What was useful

### C1: a script holds the grep list of Rule 3

- The gap: Rule 3 of `engineering-discipline` asks the agent to grep the staged diff by hand for seven texts. Examples are the notes folder path, `§`, and `Stage <N>`. No script held the list.
- The change: a standard-library script reads a diff with no context, the notes folder, and the commit message. It reports each added line that holds one of the texts. Rule 3 then says to run the script and remove each hit. Two patterns of the sources were possible additions: elided code and plan references. The measures of tellsweep and stopslop give both near-zero hits on human code.
- The proof: a unit test. Planted texts on added lines give hits. Removed lines, the notes folder, and near misses such as `StageName` give none.
- The base guess: the agent already does the grep in most runs. No record shows a run that shipped a spec anchor. So the gain is a fixed test and a few tokens, not a new behavior.
- The risk: `Stage <N>` is a real word in some domains. The script reports, and the agent judges each hit.
- The state: shipped. The priority was low.

## What shipped

Issue [#437](https://github.com/Vasar007/vasar-plugins-marketplace/issues/437), pull request [#439](https://github.com/Vasar007/vasar-plugins-marketplace/pull/439), release [v7.24.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.24.0). The same pull request holds Rule 9 of `engineering-discipline`. See [[Research-Tools-Over-Rules-Post]].

The script is `skills/engineering-discipline/scripts/shipped_text_check.py`. It reads `git diff --cached -U0` on stdin and reports the texts of Rule 3 in added lines only. It skips the notes folders. It stops on input that is no diff.

The proof:

- 31 unit tests pass.
- 31 of 31 planted bugs fail a test.
- A separate review of the script found one high defect before the merge: a run that read no diff printed a clean result. The defect is fixed.
- The hold of the suite of `engineering-discipline` covers the new text of Rule 3. Its numbers are on [[Research-Tools-Over-Rules-Post]]. The unit suite on the head of the pull request: `Ran 1915 tests`, `OK (skipped=16)`.

The two extra patterns of the scanners did not join: elided code and plan references. They give false hits in this repository, so the script does not hold them.

## What was not useful

Most rules of the sources are already in the units. `engineering-discipline` and the reviewer brief of `review-loop` hold most of them. The bug hunter and the security stage of `feature-pipeline` hold the rest. Others belong to the C# compiler and the .NET analyzers. The rules for comment text, such as elided code, chat openers, and stand-in comments, met no case in the code of the maintainer. The scores of the sources do not fit the marketplace, because a reviewer of the marketplace reports each finding with a failure scenario.

## Rules that a script can hold

| Rule | Unit | Verdict |
| --- | --- | --- |
| The grep list of Rule 3 | `engineering-discipline` | C1, shipped |
| Elided code and plan references in comments | the C1 script | No, because they give false hits in this repository |
| Stand-in comments and chat openers | the C1 script | No, because no case was found |
| Change labels such as `FIX: Removed` | the C1 script | No, because no case was found and a docs rule exists |
| New suppressions in a fix commit | `review-loop` | No, because TS54 closed it |
| Invisible characters in unit files | a test of the marketplace | No, because no hit was found |
| An empty catch-all block | none | No, because ED Rule 4 and the reviewers hold it |

## Not confirmed

- The hit rates of stopslop and tellsweep come from their own reports. The analysis did not run the scanners.
- The base guess of C1. The script has no eval case of its own. Its proof is the unit tests and the planted bugs. The hold of the suite ran with the new text of Rule 3.
- Whether the system prompt of Claude Code bans comments that narrate a change.
- The analysis did not read the machine learning, Rust, editor, and npm folders of AI-SLOP-Detector. It did not read the agent and fix commands of aislop. It did not read the prose and design rule code of stopslop, or the site and security rules of tellsweep.
