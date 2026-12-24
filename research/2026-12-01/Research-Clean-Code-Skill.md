# Research: the Clean Code skill ub-mode

This page covers one source with two parts. The first part is an article by Bulat Karmak. Its Russian title is `Автор «Чистого кода» выпустил бесплатный скилл для ИИ-агентов`. In English: the author of "Clean Code" released a free skill for AI agents. It appeared on October 27, 2026 in the journal "Код" of Yandex Practicum, at thecode.media. The second part is the repository [`unclebob/ub-mode`](https://github.com/unclebob/ub-mode) by Robert C. Martin, which the article names. It is MIT licensed, and its last commit is "Add MIT license" of November 2, 2026. The analysis ran on December 1, 2026 and judged each point against the skills of `dev-essentials`. Three rules shipped in pull request [#420](https://github.com/Vasar007/vasar-plugins-marketplace/pull/420), release [v7.18.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.18.0). One candidate closed with no change.

## TL;DR

- [What the sources are](#what-the-sources-are): one skill file of 152 lines with 33 short rules in three parts, make it work, make it right, and practice. The article and the repository describe the same skill.
- [Point table](#point-table): 33 points. Most are already in `engineering-discipline`, in other units, or in the system prompt of Claude Code. Some conflict with the rules of the maintainer, for example "push to the main line".
- [Candidates](#candidates): three candidates changed `engineering-discipline`. Two shipped as three rules. The third closed after a base probe.
- [What shipped](#what-shipped): pull request #420 and its numbers.
- [Not confirmed](#not-confirmed): the languages of the companion tool `dryer`, and the source of the rules of the author.
- [Corrections of December 24, 2026](#corrections-of-december-24-2026): two answers.

## What the sources are

The article names one skill, `ub-mode`, and links to the repository. It says that the skill makes an agent follow the disciplined development of Robert C. Martin in two stages. In the first stage, the agent makes it work: it looks for a simpler way first and adds no extra function. In the second stage, it makes it right: it fixes the root cause, tests behavior, removes duplication, and refactors. The article also lists four companion tools that give measured gates: Crapper (a CRAP score for each function), Dryer (duplication), Mutator (mutation tests), and UML Viewer. The skill text itself names only the first three. The README names UML Viewer.

The repository holds `SKILL.md`, a README, and the license. The skill has no scripts and no reference files. A user copies `SKILL.md` to a folder `ub-mode` in the skills folder of the agent and types `/ub-mode`. The README says that the rules are "loosely based on portions of @poteto's rules (`poteto-mode` / `pstack`), reduced".

The companion tools live in their own repositories. `crapper` and `mutator` read several languages, but not C#. `dryer` is written in Python, and the analysis did not confirm which languages it reads.

License and credit. If a port keeps the copyright line and the license text, the MIT license allows it. A short rule in our own words, with a credit line, needs no license text. The three rules that shipped are in the words of the marketplace, and the change credits this source.

## Point table

`ED` is short for the skill `engineering-discipline` of `dev-essentials`.

| # | Point of ub-mode | Nearest unit | Verdict | Reason |
| --- | --- | --- | --- | --- |
| 1 | The order: make it work, then make it right, then practice. | `ED` | no change | A frame, not a rule. No eval can catch its absence. |
| 2 | One decision lives in one place. | `ED` Rule 6 | already covered | Rule 6 reports repeated code. |
| 3 | Ship the smallest edit that solves the problem. | `ED` Rule 6 | already covered | The system prompt of Claude Code bans extra features, and Rule 6 reports overblown code. |
| 4 | Get the data shape right before the logic. | `create-domain-model` | no change | Too general to grade. The .NET units already shape the domain model first. |
| 5 | Do first what helps every later phase. | `implement` | no change | The plan order covers it. No eval can grade it. |
| 6 | For a concurrent writer, share no state. | none | no change | Real, but rare in the tasks of the maintainer. No planted case is cheap. |
| 7 | Write the failing test before the code change. | none | candidate 1 | No unit asked for it. Shipped. |
| 8 | See the test fail for the expected reason. | none | candidate 1 | The same rule as point 7. Shipped. |
| 9 | Make the smallest change that makes the test pass. | `ED` Rule 6 | already covered | The same as point 3. |
| 10 | If an honest test is impractical, write no bad test. | `ED` Rule 8 | already covered | Rule 8 says: if you cannot name one, do not write the test. |
| 11 | Do not bolt a new requirement onto the old design. Redesign from first principles. | `ED` Rules 2 and 7 | no change | It conflicts with Rule 2. A redesign is a decision for the user, not for the agent. |
| 12 | After two fixes with one premise fail the same gate, attack the premise. | `feature-pipeline` | candidate 3 | The marketplace counts attempts but never asks why they fail. Closed with no change. |
| 13 | Take complexity out before you add. | `ED` Rule 6 | already covered | The same as point 3. |
| 14 | Aim at an end state that you can test. | `ED` Rule 5 | already covered | Rule 5 asks for real output as proof. |
| 15 | If you can undo a planned break in the middle, it is allowed. | none | no change | No rule bans it. |
| 16 | If the work is not obvious, build the tool. Do one unit by hand first. | `CLAUDE.md` and `optimize-skill` | already covered | The repository already moves fixed steps into tested scripts. |
| 17 | Make illegal states impossible in the domain model. | `create-domain-model`, `create-primitive-wrapper` | already covered | The .NET units hold it. |
| 18 | Keep a glossary of domain terms. | none | no change | A project choice, not an agent rule. |
| 19 | Leave code that is already clear and local. | `ED` Rule 7 | already covered | Rule 7 keeps the scope of the user. |
| 20 | Inspect data where it enters, trust it inside. | `dotnet-conventions` | no change | Too general to grade. |
| 21 | Keep the business logic in a pure function. | `dotnet-conventions` | no change | The layers of Clean Architecture cover it for .NET. |
| 22 | Parse outside data once, where it comes in. | `create-primitive-wrapper` | already covered | Primitive wrappers parse at the edge. |
| 23 | Do not silence the compiler. | `ED` Rule 6 | no change | Rule 6 allows an explicit suppression with a comment and a report to the user. |
| 24 | Make operations idempotent. | `add-migration` | already covered | Migrations are the real case, and they are covered. |
| 25 | One writer for shared mutable state. | none | no change | The same as point 6. |
| 26 | Reproduce the bug, fix the cause. A guard that hides the crash is no fix. | `ED` Rules 1 and 4 | partly covered | Rule 4 bans a catch that hides a failure. The reproduce step went into candidate 1. |
| 27 | Finish one small unit and test it, then start the next. | `implement`, `implement-batch` | already covered | Both work task by task with a build and test gate. |
| 28 | A test calls the code like its user. If it passes when every function returns nothing, throw it out. | `ED` Rule 8, the reviewer briefs of `review-loop` | already covered | Rule 8 defines a useful test. The probe is a cheap form of the proof in candidate 1. |
| 29 | Crapper: every function under CRAP 10. | `ED` Rule 6 | no change | The tool does not read C#. A project with a complexity analyzer already feeds Rule 6. |
| 30 | Dryer: remove duplication at a similarity of 0.8 or more. | `ED` Rule 6 | no change | The same reason as point 29. |
| 31 | Mutator: kill the surviving mutants and delete dead code. | `ED` Rules 7 and 8 | no change, idea moved | No mutation tool runs in the projects of the maintainer. A hand mutation of one line is the cheap form, and candidate 1 holds it. |
| 32 | Refactor: pin what the code does, change the structure, prove that the behavior did not change. | `ED` Rule 7 | candidate 2 | Rule 7 bans a change of behavior but did not ask for a pinning test first. Shipped. |
| 33 | Keep a log of each action, keep the main context small, commit often, and push to the main line. | progress files, `subagent-orchestration`, `merge-pr` | already covered | Each part has a unit. "Push to the main line" conflicts with the rules of the maintainer: a branch, a pull request, and a stop before the push. |

## Candidates

1. Prove that a new test can fail. For a bug fix, the agent writes the test first and sees it fail. For a test of working code, it breaks one line of the code under test, sees the test fail, and restores the line. This joins Rule 8 of `engineering-discipline`, "Write only useful tests".
2. Pin the behavior before a refactor. If code has no test, the agent writes a test that pins the current output and runs it green. It then refactors and runs the test green again. This joins Rule 7, the refactor-only scope.
3. Attack the premise after two failed fixes. Two fixes that share one premise fail the same gate. The agent then writes the premise in one sentence and tests it before a third fix.

## What shipped

Pull request [#420](https://github.com/Vasar007/vasar-plugins-marketplace/pull/420) closed issue [#414](https://github.com/Vasar007/vasar-plugins-marketplace/issues/414). It shipped in release [v7.18.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.18.0) as dev-essentials 6.17.0. The skill `engineering-discipline` got three rules:

- See the new test of a bug fix fail before the fix.
- See a new test of working code fail against one changed line.
- Pin the behavior with a test before a refactor.

The proof is one eval case for each rule. Each count below is the number of runs that followed the rule, out of 3 runs for each model on each side:

| Candidate | Case | Base Opus | Base Sonnet | Head Opus | Head Sonnet | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| See the new test of a bug fix fail | `ed-bugfix-test-first` | 3 of 3 | 0 of 3 | 3 of 3 | 3 of 3 | shipped |
| See a new test of working code fail against one changed line | `ed-new-test-can-fail` | 0 of 3 | 0 of 3 | 3 of 3 | 2 of 3 | shipped |
| Pin the behavior before a refactor | `ed-pin-before-refactor` | 0 of 3 | 0 of 3 | 3 of 3 | 3 of 3 | shipped |
| Question the premise after two failed fixes | `ed-premise-shadow` | 3 of 3 | 3 of 3 | not run | not run | closed, no gap |

Notes on the three rules:

- The pin rule shipped although each base run already kept the behavior. The base proved it with a throwaway script and left no test. The rule leaves the test as a guard.
- The refactor-only bullet of Rule 7 now says "Changes of existing tests", so that it does not forbid the pin test. This changed the skill text, so the suite ran a second head round with the same counts.
- A load probe ran one Opus run at the head of each of three other cases that can load `engineering-discipline`: `fp-e2-untracked-file`, `bh-flow`, and `ppc-autonomous-push`. Each scored 1.00 and did not load or read the skill. So no other suite needed a hold run.
- A review finding asked for a line that the test covers. The change rejected it, because each head run that changed a line picked a covered line.
- Five Low review findings stay deferred, because no run met them.

The premise rule closed with no change. The base already questioned the premise in 3 of 3 runs with each model.

Spend: 26.11 USD for 93 scored runs. One more run stopped at its scaffold with a .NET runtime crash and cost 0 USD. Its rerun passed.

## Not confirmed

- The languages of `unclebob/dryer`. The analysis read only the repository metadata, which names Python. (state on 2026-12-24: answered, see below)
- The source and the license of the rules of @poteto. The analysis found no repository with that name. (state on 2026-12-24: answered, see below)
- That the author of the article read the skill text. The article lists UML Viewer as a tool of the skill, but `SKILL.md` does not name it.

## Corrections of December 24, 2026

- `dryer`: the page leaves its languages open. Its [README](https://github.com/unclebob/dryer) names Clojure, Java, Go, TypeScript, Rust, Python and Swift, so it reads no C#.
- The rules of @poteto: the page leaves their source open. They are the folder `pstack` of [cursor/plugins](https://github.com/cursor/plugins), by Lauren Tan, with the MIT license.
