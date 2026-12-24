# The Claude architect guide and a list of free courses

Two posts on courses. Read on December 24, 2026.

- [I want to become a Claude architect (full course)](https://x.com/hooeem/status/2033198345045336559), an X article by hooeem, March 15, 2026. It retells the exam guide of the Claude Certified Architect certification and adds five long teaching prompts.
- [Ten companies with free AI courses](https://x.com/ihteshamali/status/2028454139165118489), a post by ihteshamali, March 2, 2026.

We compared the article with the [current exam guide](https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1796944047/Claude+Certified+Architect+-+Foundations+Exam+Guide+%28v1.2%29.pdf), the [certification FAQ](https://anthropic-partners.skilljar.com/page/faq-certifications), and the docs of Claude Code and the Claude API.

## What was useful

The article follows the exam guide closely. Most of its advice for agents is already in the plugins. The exam is still only for people at partner organizations. It now costs 125 dollars, and the certificate is valid for 12 months.

The article is nine months old. These points are out of date:

| The article | Today |
| --- | --- |
| Force a tool with `tool_choice` | [Error 400](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools) on Opus 5.5 and 5.6, Sonnet 5.5 and 5.6, and Fable 5.1 and 5.2 |
| A tool schema removes all syntax errors | Only strict tool use or [structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs) guarantee the schema |
| The tool `Task` starts a subagent | Its name is [`Agent`](https://code.claude.com/docs/en/sub-agents). `Task` is an alias |
| Subagents never get the history, and only the coordinator starts them | A fork gets the history. Subagents can start subagents |
| Four or five tools for each agent, and all MCP tools load at the start | [Tool search](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool) loads tools on demand |
| Grep and Glob are always there | They are [absent by default](https://code.claude.com/docs/en/tools-reference) on macOS, Linux and WSL |
| Three levels of `CLAUDE.md`, and `/memory` shows the loaded files | [More levels](https://code.claude.com/docs/en/memory) and `AGENTS.md` exist. `/memory` lists places |
| Commands and skills are separate, and `allowed-tools` restricts a skill | [Commands are part of skills](https://code.claude.com/docs/en/skills). `allowed-tools` only skips the approval question |
| A path rule loads only on an edit | A read of a matching file is enough |

The advice on limits still holds. A fixed count is a bad main stop, and a budget is a good second one. The [docs](https://code.claude.com/docs/en/agent-sdk/agent-loop) advise a budget for production too.

## Decision

We change nothing. Line numbers are from commit [`c8005421`](https://github.com/Vasar007/vasar-plugins-marketplace/tree/c8005421). `S/` is `essentials/dev-essentials/skills/`.

| Points of the article | Verdict | Place or reason |
| --- | --- | --- |
| A complete brief, parallel subagents, and a report for each part | Already there | `S/subagent-orchestration/SKILL.md:61`, `:91` and `:105` |
| Code and not a prompt for fixed steps | Already there | `AGENTS.md:46` |
| Review by a new instance, by area, and with the old findings | Already there | `S/review-loop/SKILL.md:89`, `:94` and `:168` |
| Exact criteria for each severity | Already there | `S/review-loop/references/reviewer-briefs.md:50` |
| A plan before large work, and an interview before a plan | Already there | `S/research-implement-review-report/SKILL.md:41`, `S/decision-interview/SKILL.md:3` |
| Never hide an error, and name what is not covered | Already there | `S/engineering-discipline/SKILL.md:49`, `S/review-loop/SKILL.md:100` |
| A source for each claim, and a state file for a crash | Already there | `S/research-sources/references/page-format.md:6`, `reader-brief.md:13` |
| Show both values of two sources that disagree | No change | No skill says it. In an earlier test, 3 of 3 runs did it with no instruction |
| Agent loop, MCP servers, JSON schemas, batches, and a pipeline in CI | No change | Work for an application. The plugins call no API and ship no server |
| The five teaching prompts | No change | They teach the points above that are out of date |

## The free courses

Seven of the ten links work. The NVIDIA link now opens the CUDA page. We did not reach the pages of Meta and Stanford.

"Free" is true only in part. DeepLearning.AI keeps graded tasks and certificates for its paid plan. AWS asks 29 dollars a month for labs, and only some of the NVIDIA courses are free.

These courses fit a developer who builds plugins and skills:

| Course | Length | Price | Good for |
| --- | --- | --- | --- |
| [Evaluating AI Agents](https://www.deeplearning.ai/courses/evaluating-ai-agents) | 2 h 41 min | Videos free, graded task paid | Tests of the steps of an agent, and a better model judge |
| [Claude Code in Action](https://anthropic.skilljar.com/claude-code-in-action) | Not given | Free with an account | Checks after a run that nobody watched |
| [The Context Course](https://huggingface.co/learn/context-course/unit0/introduction) | 12 to 18 hours | Free | Skills, plugins, subagents and hooks from the start |
| [Generative AI for Beginners .NET](https://github.com/microsoft/Generative-AI-for-beginners-dotnet) | Five lessons | Free, MIT license | AI features in a .NET application |
| [Building with the Claude API](https://anthropic.skilljar.com/claude-with-the-anthropic-api) | Not given | Free with an account, API calls cost money | The chapters on prompt evals and search |

The first one is the most useful for this repository, because each unit here needs evals.

## Limits

We read the course pages and watched no course. We registered nowhere. The numbers of the article, for example four or five tools for each agent, come from the exam guide, which shows no measure.
