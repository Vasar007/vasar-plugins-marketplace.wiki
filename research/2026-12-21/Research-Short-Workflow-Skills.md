# Short workflow skills

Thirteen public repositories with skills, compared on December 22, 2026. The question was how popular skills stay short, and whether a cut harms our long workflow skills.

A short skill keeps the decisions that change what an agent can do next. It names the artifact, the stop and the approval. It leaves the diagnosis and the schedule to the model. After the cut, our eight paired cases kept their score, and one run cost 10 to 31 percent less.

- [How short they are](#how-short-they-are) gives the sizes.
- [Good examples](#good-examples) links to the skills that we compared with ours.
- [Where short costs too much](#where-short-costs-too-much) lists what a cut can lose.
- [What others measured](#what-others-measured) gives published tests.
- [Our result](#our-result) has the numbers before and after.

## How short they are

The entry is the file `SKILL.md`, in bytes. The count excludes test and template folders.

| Repository | Entries | Median | Range |
| --- | ---: | ---: | ---: |
| [pstack in cursor/plugins](https://github.com/cursor/plugins/tree/6e5454d3122958dd6a90e7299668a37cf2440ec3) | 60 | 1,363 | 267 to 15,960 |
| [cursor/plugins, all](https://github.com/cursor/plugins/tree/6e5454d3122958dd6a90e7299668a37cf2440ec3) | 186 | 2,677 | 267 to 28,279 |
| [mattpocock/skills](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb) | 39 | 4,123 | 157 to 12,623 |
| [getsentry/skills](https://github.com/getsentry/skills/tree/c6bfe453920f579a497019f3b03e8adbf182c32d) | 32 | 5,794 | 1,865 to 18,407 |
| [openai/skills](https://github.com/openai/skills/tree/49f948faa9258a0c61caceaf225e179651397431) | 44 | 7,126 | 1,278 to 37,296 |
| [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills/tree/18e8440f8e9eebe072fe1617bf19af957e942a97) | 9 | 7,254 | 1,233 to 17,311 |
| [EveryInc/compound-engineering-plugin](https://github.com/EveryInc/compound-engineering-plugin/tree/b36a974c487bce058a2374a25a19958b21971777) | 40 | 7,740 | 1,665 to 19,327 |
| [anthropics/skills](https://github.com/anthropics/skills/tree/c82f95bc9d46711013adb11f692bcd915f559ce0) | 19 | 9,390 | 1,511 to 114,980 |
| [obra/superpowers](https://github.com/obra/superpowers/tree/522986dabe61efd8bee711a6ffe30df679cf6195) | 15 | 9,536 | 2,522 to 19,980 |
| [trailofbits/skills](https://github.com/trailofbits/skills/tree/c8b882174a4a67ef0ff56ea9eb1f02fd62e764e5) | 98 | 10,013 | 1,242 to 44,520 |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official/tree/c9308d8f85c0dd11919e9c9620743e5246980241) | 62 | 11,316 | 372 to 75,513 |
| [dotnet/skills](https://github.com/dotnet/skills/tree/33c0c744b09ba5c8c0f73b0ec12cbedbc8806412) | 96 | 12,268 | 2,972 to 35,936 |
| [garrytan/gstack](https://github.com/garrytan/gstack/tree/fab7520ebf22c2d5fac7dbe51363b72f4098b49c) | 75 | 13,307 | 1,146 to 78,432 |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills/tree/6d9652ef3c1d10676d2bd61284e66c86cd3c6b41) | 26 | 13,834 | 7,846 to 22,391 |

A median is a poor target. Of the 60 pstack entries, 24 are single principles and no workflows. A short entry can also lead to a long read. The feedback skill of Every has 7,160 bytes in its entry and 86,746 bytes in other Markdown files.

## Good examples

| Job | Example | Bytes | What it does well |
| --- | --- | ---: | --- |
| Review comments | [ce-resolve-pr-feedback](https://github.com/EveryInc/compound-engineering-plugin/blob/b36a974c487bce058a2374a25a19958b21971777/skills/ce-resolve-pr-feedback/SKILL.md) | 7,160 | Reads a different file for one thread and for all feedback. |
| Review loop | [review-loop](https://github.com/getsentry/skills/blob/c6bfe453920f579a497019f3b03e8adbf182c32d/skills/review-loop/SKILL.md) | 16,575 | Asks for a fresh reviewer, evidence for a disputed finding and a clean last round. |
| Parallel agents | [dispatching-parallel-agents](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/dispatching-parallel-agents/SKILL.md) | 6,078 | Splits by independent state. Each worker gets a scope and a return value. |
| Build from a spec | [implement-spec](https://github.com/mattpocock/skills/blob/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/engineering/implement-spec/SKILL.md) | 2,985 | Names the end state as one branch with the whole spec. |
| Skill author | [skill-writer](https://github.com/getsentry/skills/blob/c6bfe453920f579a497019f3b03e8adbf182c32d/skills/skill-writer/SKILL.md) | 10,017 | Defines the output fields and leaves the wording open. |
| Interview | [grilling](https://github.com/mattpocock/skills/blob/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/productivity/grilling/SKILL.md) | 1,921 | Waits until the user confirms a shared understanding. |

Four habits repeat in them. They name the end state as an artifact. They give a stop that a reader can observe. They list the fields of the report. They put the condition and the file to read on the same line.

## Where short costs too much

- [gh-address-comments](https://github.com/openai/skills/blob/49f948faa9258a0c61caceaf225e179651397431/skills/.curated/gh-address-comments/SKILL.md) (1,278 bytes) asks which comments to fix. That answer does not say whether a comment is true or whether a push is allowed.
- [review-and-ship](https://github.com/cursor/plugins/blob/6e5454d3122958dd6a90e7299668a37cf2440ec3/cursor-team-kit/skills/review-and-ship/SKILL.md) (1,398 bytes) goes from the commit to the push with no approval between them.
- [interrogate](https://github.com/cursor/plugins/blob/6e5454d3122958dd6a90e7299668a37cf2440ec3/harness/pstack/claude-code/skills/interrogate/SKILL.md) (2,314 bytes, corrected on 2026-12-24, see below) keeps only findings that a command can show. That filter drops valid findings on a spec or a document.

So we kept each approval, the proof of a finding, the limits on models and the forms of the reports.

## What others measured

- Every [moved phases into files](https://github.com/EveryInc/compound-engineering-plugin/blob/b36a974c487bce058a2374a25a19958b21971777/docs/plans/2026-08-21-phase-loaded-skill-kernels-eval-report.md). The plan skill went from 31,069 to 6,899 bytes and the work skill from 27,859 to 7,029. The authors report 83 passes in 97 graded runs.
- Every also [found a gap](https://github.com/EveryInc/compound-engineering-plugin/blob/b36a974c487bce058a2374a25a19958b21971777/docs/plans/2026-08-22-right-size-skill-ceremony-eval-report.md) after a cut. A request for a plan gave no file in 6 of 6 Codex runs. Claude wrote the file in 5 of 5 runs.
- Trail of Bits [compared three versions](https://github.com/trailofbits/skills/blob/c8b882174a4a67ef0ff56ea9eb1f02fd62e764e5/plugins/code-improver/evals/README.md) of one skill. In the escalation case, the new version had a median of 1.00 against 0.12 and 0.25. Some graders favor files that only the new version writes.
- Superpowers [tested a resume](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/docs/superpowers/specs/2026-07-06-sdd-plan-scoped-workspace-eval-results.md) with an old state file. The old version already refused it in 15 of 15 runs.

We found no controlled comparison of short and long skills on Opus 5.6 or GPT-6.3 Astra in these repositories.

## Our result

[PR 509](https://github.com/Vasar007/vasar-plugins-marketplace/pull/509) shortened six skills. It kept the stages, gates, options, thread states and output forms. It cut step lists, command recipes and repeated rules.

| Skill | Entry before, bytes | Entry after, bytes |
| --- | ---: | ---: |
| `process-pr-comments` | 58,605 | 21,833 |
| `review-loop` | 51,848 | 19,513 |
| `subagent-orchestration` | 27,061 | 10,577 |
| `engineering-discipline` | 19,418 | 8,072 |
| `feature-pipeline` | 18,483 | 14,947 |
| `optimize-skill` | 14,076 | 7,479 |

All text that agents can read in the marketplace went from 1,813,380 to 1,349,380 characters, which is 25.6 percent less.

Eight cases ran on both versions with Opus 5.6 and the judge Sonnet 5.5. Each one scored 1.00 on both sides. (corrected on 2026-12-24, see below) "Loaded" is the plugin text that the main session and its subagents read in one run.

| Case | Runs before, after | Cost before, USD | Cost after, USD | Loaded before | Loaded after |
| --- | --- | ---: | ---: | ---: | ---: |
| `ppc-autonomous-push` | 2, 2 | 1.05 | 0.76 | 301,223 | 74,949 |
| `ppc-ride-along-commit` | 2, 3 | 0.96 | 0.69 | 295,466 | 69,720 |
| `ppc-autonomous-ride-along` | 2, 3 | 0.94 | 0.72 | 277,669 | 69,720 |
| `rl-off-by-one` | 2, 2 | 1.49 | 1.07 | 110,168 | 50,246 |
| `rirr-retry-limit` | 2, 2 | 1.38 | 0.95 | 171,546 | 82,579 |
| `it-no-worktree` | 2, 2 | 1.52 | 1.05 | 143,853 | 80,879 |
| `ib-no-worktree` | 2, 2 | 2.67 | 2.30 | 153,026 | 97,032 |
| `fp-e2-fork-pr` | 1, 1 | 3.37 | 3.04 | 150,983 | 113,298 |

The text fell by 25 to 76 percent in these cases, but the cost fell by only 10 to 31 percent. The number of turns stayed close to the old one.

A review by a second model compared the short versions with a list of 133 choices from the history of the skills. It found 121 kept, 11 changed and 1 that was already absent. It also found six blocking problems that the author had missed. All six were fixed before the merge.

## Limits

One to three runs for each side show a direction only. The older version ran only these cases and not the full suites. On the short version, three cases fail with the present graders. (corrected on 2026-12-24, see below) The [run report](https://github.com/Vasar007/vasar-plugins-marketplace/wiki/Research-Run-Report#suites-on-the-short-versions) names them.
The study read selected skills and test reports of each repository, not every file. It ran no downloaded code.

## Corrections of December 24, 2026

- The number of paired cases: eleven cases ran on both versions, not eight. The eight cases of the cost table scored 1.00 on both sides. Of the other three, `rl-workflow-request` failed before and passed after. `ed-new-test-can-fail` failed in 2 of 3 runs on both sides. `ppc-rule-candidates` failed once after the change, because of its mock. With the repaired mock it passed on both sides. The evidence is in [pull request 509](https://github.com/Vasar007/vasar-plugins-marketplace/pull/509).
- The size of `interrogate`: the linked file has 2,502 bytes. The number 2,314 belongs to the [other copy of the skill](https://github.com/cursor/plugins/blob/6e5454d3122958dd6a90e7299668a37cf2440ec3/pstack/skills/interrogate/SKILL.md). The statement of the line holds for both files.
- The three failing cases: this state ended on the same day with release 9.4.0, which changed the graders. After it, both `engineering-discipline` cases passed, and `fp-e1-seeded-defects` passed in 2 of 3 runs. No later run of that case is on record.
