# Transfer and context budgets in T3 Code

[pingdotgg/t3code](https://github.com/pingdotgg/t3code), MIT license, read at commit [`146d4b6`](https://github.com/pingdotgg/t3code/tree/146d4b690b0a8f9b92916c4ae0b991fcd708c31e) on December 22, 2026.

T3 Code measures two things for its pull requests that a reviewer cannot see in the diff: the traffic of a thread, and the text that an agent has to read. The first has a ceiling. The second cannot grow unless a maintainer accepts it with a label.

## The section "Thread transfer impact"

A bot adds this section to the pull request. CI runs fixed scenarios, such as a short turn, a resume or a cold open of a long thread. It counts bytes, messages and rows. Then [a script](https://github.com/pingdotgg/t3code/blob/146d4b690b0a8f9b92916c4ae0b991fcd708c31e/.github/scripts/thread-transfer-report.cjs) compares the result with `main` and with a ceiling.

These rows are from [one report](https://github.com/pingdotgg/t3code/pull/37015#issuecomment-6887701208):

| Provider | Metric | Main | This PR | Ceiling |
| --- | --- | ---: | ---: | ---: |
| Codex | Total thread wire | 5.0 KiB | 5.0 KiB | 6.8 KiB |
| Codex | Live turn, WebSocket decoded | 21.5 KiB | 21.5 KiB | 24.4 KiB |
| Claude | Live turn, WebSocket decoded | 21.9 KiB | 21.9 KiB | 24.4 KiB |
| Claude | Live turn messages | 1 | 1 | 8 |

Three details make the report useful:

- The report also names a change of a ceiling. So a pull request cannot raise its own limit unseen.
- If a run gives no result, the comment says so. Missing data does not look like a pass.
- The job that writes the comment loads its script from the default branch and never runs code of the pull request. Its token can write, so this matters.

## The budget for agent text

[A second workflow](https://github.com/pingdotgg/t3code/blob/146d4b690b0a8f9b92916c4ae0b991fcd708c31e/.github/workflows/agent-context-budget.yml) guards the context of the agent. A JSON file holds the measured sizes, and by the comment in the workflow, a test keeps that file equal to the real context.
If a pull request raises a value above `main`, the check fails. The author cuts the text, or a maintainer adds the label `agent-context-increase`. The comparison uses the parent of the merge commit. A newer and lower value on `main` causes no false alarm.

## Decision

| Point | Verdict | Result in the marketplace |
| --- | --- | --- |
| Show the size of agent text in the pull request | Changed | Since [release 9.3.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v9.3.0), CI writes the size of the listing and of each changed skill to the job summary. |
| A failed check for text that grows | Candidate | Our report is advisory. A limit with a label fits the same data. No such limit exists yet. (corrected on 2026-12-24, see below) |
| Measure network traffic | No change | The plugins have no server and no client of their own. |

## Limits

We read the workflows, a part of the script and the report of two pull requests. We ran none of the benchmarks. Several other pull requests had a comment with no result for the last commit.

## Corrections of December 24, 2026

- A failed check for text that grows: the page says that no such limit exists. If the names and descriptions of a plugin go over a fixed budget, [a test](https://github.com/Vasar007/vasar-plugins-marketplace/blob/main/tests/test_plugin_cli.py) fails. The repository has this test since October 2026. The bodies of the skills have no limit, so the verdict stays "Candidate".
