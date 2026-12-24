# The agentic test framework e2e

[Video by thehypekevin](https://x.com/thehypekevin/status/2106088618855182523), October 2, 2026, about the [launch post](https://x.com/o_kwasniewski/status/2105675143464763540) of October 1. The code is in [e2e-inc/e2e](https://github.com/e2e-inc/e2e), Apache-2.0 license, read at commit `100431cc` on December 24, 2026.

e2e runs tests of a user interface. One test can hold exact steps and agent steps. An exact step names a button. An agent step names a goal, and a model finds the buttons. After a pass, the tool saves the clicks. The next run repeats them with no model call. If the screen changed, the model takes over again.

## What was useful

- The judge of an agent step sees the final screen, and not the notes of the agent that acted.
- A test that repairs itself can also accept a wrong change. For a release, the option `--strict-cache` fails in place of a repair of an agent step.
- The tool ships a skill that writes a recipe for one app: how to start it, test it, keep the evidence and clean up.

## Decision

Line numbers are from commit [`c8005421`](https://github.com/Vasar007/vasar-plugins-marketplace/tree/c8005421). `S/` is `essentials/dev-essentials/skills/`.

| Point | Verdict | Place or reason |
| --- | --- | --- |
| An agent must bring evidence that its work runs | Already there | `S/engineering-discipline/SKILL.md:55`, `S/subagent-orchestration/SKILL.md:95` |
| A judge that does not see the notes of the author | Already there | `S/subagent-orchestration/SKILL.md:48` |
| Exact and agent steps in one test, saved clicks, self-repair | No change | Features of this tool. The plugins have no unit for UI tests |
| Any model and any app, on a PC and in CI | No change | Windows desktop and Electron are experimental |
| A skill and an MCP server with a live session of the app | No change | The vendor ships both. Our clients already have browser tools |
| A recipe skill for each app | No change | A rule and a script in the project do this job |
| Test design rules for lists, filters and totals | No change | `S/engineering-discipline/SKILL.md:79` asks for the bug that a test catches |
| A model picks the tests for a pull request | No change | `S/subagent-orchestration/SKILL.md:101` runs the full test command before a push |
| 50 pull requests a day | No change | The video has no measure |

The docs of e2e say that it can bring WinUI apps to the front. So it does not fit a desktop app whose tests must not take the focus. If the UI tests of a web project often break after harmless changes, we look again.

## Limits

We read the README, both skills, parts of the docs, a transcript of the video and samples of its frames. We did not run the tool. The video says that e2e uses Playwright for browsers. The README now says that it does not. The command line tool sends anonymous usage data by default, and `E2E_TELEMETRY_DISABLED=1` turns this off.
