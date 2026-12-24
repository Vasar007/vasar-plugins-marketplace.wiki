# MCP servers and CLI tools

Tool definitions of an MCP server no longer fill the context, because Claude Code and Codex load them on first use.
A GitHub task still costs more through MCP tools than through the `gh` CLI. The same holds for a Trello read against the REST API.
The skills will name `gh` first, so that one text works in each client. (state on 2026-12-24: shipped in 9.0.0)

- [Method](#method) gives the clients, the tasks and the numbers that each run reports.
- [Cost of the tool definitions](#cost-of-the-tool-definitions) shows what a connected server costs before use.
- [GitHub](#github) compares `gh`, the GitHub MCP server and a hosted connection on four tasks.
- [Trello](#trello) compares two MCP servers with one REST call.
- [Public sources](#public-sources) lists earlier measurements and their dates.
- [State of the candidates](#state-of-the-candidates) gives the planned changes and the limits of the evidence. (state on 2026-12-24: changes shipped)

## Method

The measure ran on December 14, 2026 on a Windows PC. It used Claude Code 2.1.346 with `claude-opus-5-5`, Codex CLI 0.177.4 and `gh` 2.106.0.
Each run was one headless session in an empty folder: `claude -p <prompt> --output-format json` or `codex exec --json --ephemeral <prompt>`.
The prompt named the task and the one permitted tool family. The personal instructions and hooks of the maintainer stayed active.

In Claude Code, `--strict-mcp-config` with `--mcp-config <file>` selected the servers.
The numbers come from `usage`, `num_turns`, `total_cost_usd` and `duration_api_ms` of the result.
In Codex, `-c mcp_servers.<id>.enabled=false` and `--disable apps` selected the servers. The numbers come from the `turn.completed` event.
The cost is the API price that Claude Code reports. Codex reports no cost.

The prompt cache was warm. Each task ran one or two times for each route. Each route gave the correct answer in each run.

| ID | Task, read only |
| --- | --- |
| T1 | Read one issue with its comments and summarize it. |
| T2 | Read one pull request with 12 inline review comments and summarize each comment. |
| T3 | List the 20 newest issues. |
| T4 | Count the 60 inline review comments of one pull request for each file. |
| T5 | Count the open cards in each list of one Trello board. |

## Cost of the tool definitions

The table shows the input tokens of one Claude Code request with no tool call.

| Servers | Tool search active (default) | `ENABLE_TOOL_SEARCH=false` |
| --- | --- | --- |
| None | 58,613 | 88,071 |
| GitHub only, 46 tools | 59,877 | 108,995 |
| 10 servers, 219 tools | 63,092 | 180,070 |

With tool search, only the tool names and the server instructions load. The GitHub server adds 1,264 tokens to each request.
Without tool search, it adds 20,924 tokens. That setting also loads the deferred built-in tools, which explains the first row.
After the first use of a tool, its definition stays in the context. `pull_request_read` has 982 tokens.

In Codex, a run with two requests used 37,085 input tokens with all servers and 35,416 with none.
So four MCP servers and the hosted connections together cost about 800 tokens for each request.

## GitHub

Claude Code, mean of the runs. "Tokens" counts the input of all requests in the run.

| Task | Route | Turns | Tokens | Cost, USD | API time, s |
| --- | --- | --- | --- | --- | --- |
| T1 | `gh` | 2 | 118.4k | 0.248 | 5.7 |
| T1 | MCP | 4 | 182.9k | 0.285 | 7.2 |
| T2 | `gh` | 3 to 4 | 151.2k | 0.293 | 11.0 |
| T2 | MCP | 4 to 5 | 219.8k | 0.337 | 11.3 |
| T3 | `gh` | 2 | 118.1k | 0.251 | 7.1 |
| T3 | MCP | 3 | 183.5k | 0.290 | 7.9 |
| T4 | `gh` | 2 | 118.2k | 0.253 | 8.4 |
| T4 | `gh`, no field hint | 4 | 197.8k | 0.422 | 10.7 |
| T4 | MCP | 4 | 246.8k | 0.325 | 12.8 |

A session with no tool call costs about 0.23 USD, because each new session writes about 28,000 tokens to the cache.
Through MCP, a task costs 15 to 28 percent more, and the client processes 1.5 to 2.1 times the tokens.
Two things cause the difference. Each MCP run starts with a tool search, and each resource needs its own call.
`gh` joined the issue and its comments in one call, and it counted the T4 comments in the shell.

`gh` needs a field list. Without the hint, the T4 run printed each full comment and cost more than the MCP run.
In T4, the MCP result had 49.5 KB. Claude Code saved it to a file, and the model parsed that file with a script.

Codex, total input tokens of the run:

| Task | `gh` | GitHub MCP server | Hosted GitHub connection |
| --- | --- | --- | --- |
| T1 | 128.5k and 145.2k | 126.6k | 129.9k and 156.9k |
| T2 | 129.4k | 155.1k | 175.7k |
| T3 | 100.8k and 106.3k | 105.2k | 128.1k and 160.4k |
| T4 | 102.2k | 104.8k | 174.8k |
| Sum of the means | 471.9k | 491.7k | 638.1k |

The personal instructions add a noise of about 15,000 tokens to each Codex run.
`gh` and the GitHub MCP server differ by 4 percent, which is inside that noise. The hosted connection costs about 35 percent more than `gh`.

The table shows the characters that the GitHub calls returned in one run.

| Task | `gh` with `--jq` | GitHub MCP server | Hosted GitHub connection |
| --- | --- | --- | --- |
| T1 | 2.1k | 3.4k to 3.9k | 5.8k |
| T2 | 8.8k to 9.9k | 12.9k to 14.2k | 230k |
| T3 | 1.5k | 3.0k to 3.4k | 35.9k |
| T4 | 1.8k to 2.2k | 49.5k to 53.3k | 257k |

The connection numbers are the size in the Codex event stream. The token totals show that the model read far less. The cause is unknown.

## Trello

All three routes gave the same counts for T5.

| Route | Calls | Result, characters | Claude Code tokens | Cost, USD | Codex tokens |
| --- | --- | --- | --- | --- | --- |
| REST API with `curl` | 1 | 104 | 126.4k | 0.313 | 99.1k |
| Community MCP server | 9 | about 7k | 260.8k | 0.410 | 99.9k |
| Hosted Trello connection | 6 to 11 | 10.6k to 265k | 509.0k | 0.533 | 191.4k |

The REST call was `GET /1/boards/{id}/lists` with `cards=open`, `card_fields` and `fields=name`.
It reads the key and the token from two environment variables. The [REST reference](https://developer.atlassian.com/cloud/trello/rest/api-group-boards/) documents the `fields` parameter.
The [rate limits](https://developer.atlassian.com/cloud/trello/guides/rest-api/rate-limits/) allow 100 requests in 10 seconds for each token.

T5 counts many cards, which is the best case for REST. No run measured a read of one card or a write.
The search found no official Trello CLI. Two community tools exist: [Scale-Flow/trello-cli](https://github.com/Scale-Flow/trello-cli) and [kevin-secrist/trello-cli](https://github.com/kevin-secrist/trello-cli).
Their release dates and licenses are not confirmed.

## Public sources

| Source | Date | What it reports |
| --- | --- | --- |
| [Anthropic, advanced tool use](https://www.anthropic.com/engineering/advanced-tool-use) | 2025-11-24 | Tool search cut the start cost from about 77k to about 8.7k tokens. The GitHub server alone had about 26k. |
| [Anthropic, code execution with MCP](https://www.anthropic.com/engineering/code-execution-with-mcp) | 2025-11-04 | Code that calls MCP tools cut one workflow from 150,000 to 2,000 tokens. |
| [Scalekit](https://scalekit.com/blog/mcp-vs-cli-use) | 2026-03-11 | A vendor study. `gh` used 1,365 tokens and the GitHub MCP server used 44,026 for the simplest task. |
| [Mario Zechner](https://mariozechner.at/posts/2025-08-15-mcp-vs-cli/) | 2025-08-15 | 120 runs of terminal tools with no clear winner. |
| [Claude Code best practices](https://code.claude.com/docs/en/best-practices) | No date | Names `gh` as the tool for pull requests and review comments. |

The posts of August 2025 came before tool search. Their numbers describe a client that loads each definition at the start.
The [GitHub MCP server](https://github.com/github/github-mcp-server/blob/main/docs/remote-server.md) can limit its tool sets with a header. With tool search, that saves almost nothing.

## State of the candidates

Two changes are planned for the skills under `essentials/dev-essentials/`. (state on 2026-12-24: shipped in 9.0.0 and 9.1.0)

1. The GitHub conventions skill names `gh` first and gives a field recipe for each call: `--json` with `--jq`, `gh api --paginate --jq`, and a count in the shell.
   If `gh` is missing or has no sign-in, a run tries a GitHub MCP server. If that route fails too, it reports the failure.
2. The other skills name no tool of one client. A Codex session has no `mcp__plugin_github_github__*` tools, so that text works only in Claude Code today. (state on 2026-12-24: changed in 9.1.0)

The REST list of review comments has no thread state. A workflow that needs it reads `isResolved` with `gh api graphql`.

A Trello skill with REST recipes is a candidate only. No test of it ran.

The evidence has limits. Each cell has one or two runs, one model for each client, and read-only tasks.
The two clients use different tokenizers, so compare routes inside one client only.
No run used a cloud session, where `gh` needs its own sign-in.

## Corrections of December 24, 2026

- State of the two changes: the page calls them planned. [Release 9.0.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v9.0.0) made `gh` the first route, and [release 9.1.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v9.1.0) moved the GitHub steps of the other units to that route.
