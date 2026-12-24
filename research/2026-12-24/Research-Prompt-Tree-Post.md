# Post on the tree view of prompts

[Post by ThePrimeagen](https://x.com/theprimeagen/status/2124306014031777929), November 22, 2026. Read on December 24, 2026.

The post agrees with "TJ". It calls the tree view of prompts "the best thing ever". It has no link, no picture and no quoted post.

## What it refers to

It very probably means a tool of TJ DeVries. He showed it three days earlier in [a post with a picture](https://x.com/teej_dv/status/2123305053222039763). The two men host a podcast together. No post links the two, so this is our inference.

The tool draws the threads of his agents as a graph. A conversation can start new agents, and their results go back into other conversations. Discussions run in parallel. Implementation tasks wait in a queue. He built it in one day and names no repository.

In the picture, each node shows a title, the kind of work, the model and one state. Examples of a state are Discussing, Building, Queued, Needs you and Done. The node that needs the person is orange, and it counts the nodes that it unblocks.

## What was useful

Two details help a person who runs many agents. The picture shows first what waits for the person. It also shows how much work each answer sets free. A list of threads shows neither one.

## Decision

Line numbers are from commit [`c8005421`](https://github.com/Vasar007/vasar-plugins-marketplace/tree/c8005421). `S/` is `essentials/dev-essentials/skills/`.

| Point | Verdict | Place or reason |
| --- | --- | --- |
| A live graph of threads with a state for each node | No change | The client owns the threads. A plugin of skills cannot draw a live view |
| Mark what waits for the person, and count what it unblocks | No change | A good idea for the report of a large plan. No unit of the plugins writes such a report |
| Discuss in parallel, and build in a queue | Already there | `S/implement-batch/SKILL.md:60` plans in parallel and builds one task at a time |
| A program or a workflow as a tree of states and steps | Already there | `S/create-html-artifact/references/code-flow-map.md` gives this map as text or as a page |

If the author publishes the tool, we will look again.

## Limits

X showed three replies and then asked for a login. We stopped there. None of the three replies names the tool.
