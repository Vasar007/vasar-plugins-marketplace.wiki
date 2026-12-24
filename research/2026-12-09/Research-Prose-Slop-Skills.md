# Research: three skills that remove the marks of AI text from prose

This page covers three small repositories on one subject. Each one is a skill that finds and removes the marks of AI text in prose. The first is [`hardikpandya/stop-slop`](https://github.com/hardikpandya/stop-slop), read at commit `8da1f03` of March 18, 2026. The second is [`manavmishra/ZeroSlop`](https://github.com/manavmishra/ZeroSlop), read at commit `d53bfa5` of November 24, 2026. The third is [`markstent/slop-chips`](https://github.com/markstent/slop-chips), read at commit `491b37c` of November 30, 2026. Each one is MIT licensed. The analysis ran on December 9, 2026. It judged each point against the units of the marketplace and against the outside plugin `simple-english`, which the maintainer uses for each session.

## TL;DR

- [What the sources are](#what-the-sources-are): three lists of the marks of AI prose, each with a method to remove them. ZeroSlop also has a Python scorer with 273 weighted regexes.
- [What was useful](#what-was-useful): no point is a candidate for the marketplace. Five points are proposals for the linter of `simple-english`, which is a repository of another author.
- [What was not useful](#what-was-not-useful): 36 points, PS1 to PS36. 17 are already in `simple-english` or in a unit of the marketplace. 19 get no change.
- [State of the proposals](#state-of-the-proposals): the maintainer decided to post no upstream issue for now.
- [Not confirmed](#not-confirmed): the numbers of the sources and the parts that the analysis did not read.
- [Corrections of December 24, 2026](#corrections-of-december-24-2026): the regex count and lists of three.

## What the sources are

stop-slop has 8 core rules, a list of filler phrases, and a list of sentence forms to avoid. It also has a score of five dimensions from 1 to 10. Its rules are strict. For example, it bans each adverb and each sentence that starts with `What` or `When`.

slop-chips works in two passes. The first pass strips the marks from a catalog of eleven sections. The second pass rewrites the text toward ten principles of good non-fiction prose. Its catalog adds two families that the other sources lack: leftovers of chat products, and the template of an AI change summary in commit and PR text.

ZeroSlop is the largest. Its catalog names about 115 marks in six families. Its scorer measures phrases, the spread of sentence lengths, bold spans, emoji, and dashes. A fact gate compares the names, numbers, and links before and after a rewrite. A list of the marks of over-correction tells the agent which fake human marks it must not add.

The three sources agree on a core set:

- No em dash and no en dash.
- A list of words that AI text uses too often, for example `delve` and `tapestry`.
- No contrast forms such as `not X, it is Y`, and no list of three for rhythm.
- No filler openers, no chatbot closers, and no summary paragraph.
- No tail of a clause with an `-ing` verb after a comma.
- No bold as emphasis, and no emoji.

The MIT license of each repository allows a copy into the MIT repository of the marketplace, with its copyright line and license text. slop-chips says that its style guide comes from copyrighted books, so its quotes of those books are not ours to copy.

## What was useful

No point passes the bar for the marketplace. The maintainer runs each session with `simple-english`, which already gives most of the rules. The marketplace lints its own Markdown with the linter of that plugin. In the last 80 merged PR bodies, the analysis found none of the phrases of an AI change summary. A search found no leftover of a chat product.

The sources hold several fixed marks that a script can find. The prose linter of the marketplace is `evals/ste_lint.py` of `simple-english`, so each script rule is a proposal for that repository. The analysis ran the installed linter 2.1.1 on one probe sentence for each mark. Each probe below gave zero hits.

| Name | Proposal for `simple-english` | Probe sentence | Rank |
| --- | --- | --- | --- |
| U1 | Add more verb stems to the pattern for an `-ing` tail. Examples are `underscor`, `emphasiz`, `reflect`, `showcas`, `foster`, and `enhanc`. The skill text already bans each such tail. The linter knows 14 stems. | `The release adds a cache, underscoring the focus on speed.` | 1 |
| U2 | Count two narrow contrast forms: `not just X, but` or `it is`, and a sentence with `is not X` followed by `It is Y`. The skill text already bans them. | `It is not just a cache. It is a new storage layer.` | 2 |
| U3 | In the reference file for commit and PR text, ban the template of an AI change summary. Change the word swap from `enhance` to `improve` into `say what changed`. | `Refactored the auth module to improve maintainability while preserving existing functionality.` | 3 |
| U4 | Count the leftovers of chat products: `oaicite`, `utm_source=chatgpt.com`, and placeholders such as `[Your Name]`. The pattern must run before the linter replaces URLs. | `See https://example.com/a?utm_source=chatgpt.com for the steps.` | 4 |
| U5 | Count bold in the middle of a sentence in a document, except a label at the start of a line. Today the linter counts bold only in a reply. | `The tool reads the **main** file.` | 5 |

U1 has the lowest risk, because it is one line in a regex. U2 and U5 can flag correct text: a real correction uses the contrast form, and many READMEs use bold labels. U3 and U4 fix marks that the maintainer does not meet. After any of these changes, the marketplace takes the new linter version and updates its lint baseline and its stub copy of the plugin.

## What was not useful

`SE` is the plugin `simple-english`. `SS` is stop-slop, `SC` is slop-chips, and `ZS` is ZeroSlop.

| Id | From | Point | Verdict and reason |
| --- | --- | --- | --- |
| PS1 | SS, SC, ZS | No em dash or en dash | Already there. The rule and the linter of `SE` |
| PS2 | SS, SC, ZS | A list of overused words | Already there. The word list of 69 terms of `SE`, and the word list of `doc-styles` |
| PS3 | SS, ZS | Delete intensifier adverbs such as `genuinely` | No change. They are rare in the text of the marketplace, and a ban on each adverb cuts facts |
| PS4 | SC, ZS | No `-ing` tail after a comma | Already there in the text of `SE`. The linter gap is U1 |
| PS5 | SS, SC, ZS | No contrast forms | Already there in the text of `SE`. The linter gap is U2 |
| PS6 | SS, SC, ZS | No list of three for rhythm | No change. Each source says that it needs judgment (corrected on 2026-12-24, see below) |
| PS7 | SC, ZS | `is` and `has`, not `serves as` | No change. No hit in the text of the marketplace |
| PS8 | SS, SC, ZS | State the fact, not its importance | Already there. `SE` |
| PS9 | SS, SC, ZS | No throat-clearing openers | Already there. The reply rule of `SE` puts the answer first |
| PS10 | SC, ZS | No chatbot residue | Already there. The reply rule and the stop hook of `SE` |
| PS11 | SS, SC, ZS | No summary paragraph | Already there. `SE` |
| PS12 | SC, ZS | No vague attribution | Already there. `SE` |
| PS13 | SC, ZS | No stacked hedges | Already there. The modal rule of `SE` |
| PS14 | SC, ZS | No bold as emphasis, no emoji | Already there in the text of `SE`. The linter gap is U5 |
| PS15 | SC, ZS | Sentence case in headings | No change. A house style, not a mark of AI text in technical docs |
| PS16 | SC, ZS | Leftovers of chat products | No change for the marketplace. Claude Code does not write them. See U4 |
| PS17 | SC, ZS | No staccato runs of short sentences | No change. `SE` bans telegraph style and asks for joining words |
| PS18 | SS, SC | No false agency such as `the data tells us` | No change. Technical idioms such as `the function returns` are correct, and no safe regex exists |
| PS19 | SS, ZS | Name the actor | Already there. `SE` |
| PS20 | SC | No template of an AI change summary | No change for the marketplace. 80 merged PR bodies hold none of its phrases. See U3 |
| PS21 | SC | Name a kept behavior only for a change that puts it at risk | Already there. `compose-pr` names kept behavior only for a change of shared code |
| PS22 | SC | Strip first, then rewrite toward a style | No change. `SE` is a rule set and a target style in one. An earlier page closed a humanizer skill |
| PS23 | SS, SC, ZS | A score from 0 to 100 | No change. A score by judgment is not repeatable, and no unit needs one |
| PS24 | SC, ZS | Never invent a fact to sound concrete | Already there. `SE` and `compose-pr` |
| PS25 | ZS | A fact gate on names, numbers, and links | No change. `trim-artifacts` compares ids and protected blocks. A gate on numbers fails on correct cuts of stale counts |
| PS26 | ZS | A list of the marks of over-correction | No change. No unit rewrites a voice |
| PS27 | SC, ZS | Flag only a cluster of marks | No change. The linter is a gate, and the lint baseline keeps each accepted hit with a reason |
| PS28 | ZS | Modules for social posts and email | No change. No unit writes them |
| PS29 | ZS | Simulated readers, voice profiles, a learned word list | No change. Out of scope |
| PS30 | SC | A free self-audit question | No change. The last section of `SE` gives concrete searches that a grader can test |
| PS31 | SC, ZS | No synonym cycling | Already there. `SE` and its linter |
| PS32 | SC, ZS | Plain words, not stiff ones | Already there. The word swaps of `SE` |
| PS33 | ZS | A metric on the spread of sentence lengths | No change. `SE` caps the sentence length on purpose, so the metric counts correct text as AI text |
| PS34 | SS | Ban all adverbs and sentences that start with `When` | No change. Technical text puts a condition first, often with `If` or `When` |
| PS35 | ZS | No heading that a restatement follows | Already there. `SE` and the cut rules of `trim-artifacts` |
| PS36 | SC | A list of words that newer models overuse | No change. Many of them are common technical words, and no measure supports the list |

## State of the proposals

The maintainer decided to post no upstream issue for now. The page keeps the five points U1 to U5, so a later run can pick them up. A proposal is a change of the repository of `simple-english`, so it goes to its author, not into the marketplace. No change shipped in the marketplace, and no eval ran.

## Not confirmed

- The ZeroSlop numbers on the spread of sentence lengths for human prose and for AI prose. The analysis did not read the study.
- The ZeroSlop claim of a study of 89,239 Reddit posts.
- The slop-chips claims on the rise and fall of each mark over time. The file gives no source.
- The count of marks in ZeroSlop. Its files say 113, 115, and 294 regexes. The analysis counted 273 regexes in its pattern file. (corrected on 2026-12-24, see below)
- The analysis did not read eight reference files of ZeroSlop, its corpus folder, or most of its scripts.
- The probes ran only through the installed linter. No eval ran for a base result.

## Corrections of December 24, 2026

- Regex count of ZeroSlop: the page doubted the figure of 294. At commit `d53bfa5`, `data/patterns.json` holds 273 regexes and the overlay `data/learned.json` holds 21, so 294 is right.
- PS6: the page said that each source asks for judgment on a list of three. slop-chips and ZeroSlop do, but stop-slop bans each one (`references/structures.md`, table "Rhythm Patterns").
