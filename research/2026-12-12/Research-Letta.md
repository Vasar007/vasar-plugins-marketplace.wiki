# Research on Letta and the cost of memory in a prompt

The [Letta repository](https://github.com/letta-ai/letta/blob/8816d3a8516893bfdc0fa14bfb1235226012e295/README.md#L3-L5) now points to Letta Code.
Its [archive note](https://github.com/letta-ai/letta/blob/8816d3a8516893bfdc0fa14bfb1235226012e295/README.md#L36-L38) puts the former server on a separate branch.
I read the pointer of October 18 and [Letta Code 0.34.99](https://github.com/letta-ai/letta-code/blob/e1228ed1f79068ff478ece635a80d4dd41ad5302/package.json) on December 12, 2026.
The active commit is `e1228ed1f79068ff478ece635a80d4dd41ad5302` from that day.

The [pointer](https://github.com/letta-ai/letta/blob/8816d3a8516893bfdc0fa14bfb1235226012e295/LICENSE) uses Apache 2.0. The [code license](https://github.com/letta-ai/letta-code/blob/e1228ed1f79068ff478ece635a80d4dd41ad5302/LICENSE#L192-L198) excludes brand assets.
For redistribution, keep the license, relevant notices and any applicable NOTICE text. Mark changed files. Leave out brand assets.
The [guide](https://github.com/letta-ai/letta-code/blob/e1228ed1f79068ff478ece635a80d4dd41ad5302/README.md#L62-L68) describes a cloud default and a local choice. A local store alone gives no proof of local inference.

## What was useful

The [core skill](https://github.com/letta-ai/letta-code/blob/e1228ed1f79068ff478ece635a80d4dd41ad5302/src/skills/builtin/letta/maintaining-core-memory/SKILL.md#L85-L101) asks whether a future request can reach the right file from the first view.
The [deferred skill](https://github.com/letta-ai/letta-code/blob/e1228ed1f79068ff478ece635a80d4dd41ad5302/src/skills/builtin/letta/maintaining-deferred-memory/SKILL.md#L50-L70) explains how to guide the next read.
A small experiment can compare an index with a shorter version. Give each reader the same task and count every extra read.

## What was not useful

The [size estimate](https://github.com/letta-ai/letta-code/blob/e1228ed1f79068ff478ece635a80d4dd41ad5302/src/agent/system-prompt-size.ts#L17-L20) uses four bytes per token.
Its [file list](https://github.com/letta-ai/letta-code/blob/e1228ed1f79068ff478ece635a80d4dd41ad5302/src/agent/system-prompt-size.ts#L60-L82) covers only root Markdown for the second memory format.
It cannot measure the whole cost of an answer. Record the first view and all later reads separately.

## State of the candidate

The cost measure belongs in a controlled search test. There is no separate skill proposal.
The built-in skills depend on the Letta runtime and its memory repository.
No trial measured the benefit or the cost of a port to Claude Code or Codex.
