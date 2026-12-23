# Build the workshop before the software factory

[Talk by Armin Ronacher](https://www.youtube.com/watch?v=JNexz3Tbiu8), published November 22, 2026, and [a short video by Matt Pocock](https://www.youtube.com/shorts/r8FYE2ZOj0E), October 16, 2026. Read on December 23, 2026.

The talk looks at the agent sessions of the speaker from March to November 2026. The runs got longer: the 90th percentile grew from 2.4 to 14 minutes for each prompt. The number of prompts stayed between 103 and 190 a day. The conclusion is that the attention of the person is the limit.

At about 70 percent of a run, before verification, Ronacher asks the agent for a short summary as an HTML page, because in many cases nobody reads the code any more.

## Decision

Line numbers are from commit [`6eaa32b5`](https://github.com/Vasar007/vasar-plugins-marketplace/tree/6eaa32b5). `S/` is `essentials/dev-essentials/skills/`.

| Point | Verdict | Place or reason |
| --- | --- | --- |
| A summary page at about 70 percent of a run | No change | The plan is an earlier and cheaper point to change the direction (`S/research-implement-review-report/SKILL.md:41`). In the partial and full modes nobody waits for a page in the middle |
| Short reports, because attention is the limit | Already there | `S/subagent-orchestration/SKILL.md:111` |
| Object early, and work only as fast as you understand | Already there | The plan sign-off of the interactive mode |
| Open formats, agents that stop and resume, small models that classify | No change | Work for a project or a client, not for a plugin |
| Pocock: put UI logic into a reducer, so tests need no browser | No change | Good advice for a frontend project. The marketplace has no frontend skill |

We look at the summary again if a user rejects a finished run for a wrong direction that the plan did not show.

## Limits

The numbers come from the sessions of one person, and we did not see the data. We read the captions of both videos and the slides of the talk, but not the frames of the short video.
