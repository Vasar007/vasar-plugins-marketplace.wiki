# What SuperClaude installs for commands and modes

Keep the shared files and the current approval rules. The two delivery routes differ in 15 command files. The confidence score can grade flags that the caller sets. Neither result supports an installation.

- [What the source is](#what-the-source-is)
- [Point table](#point-table)
- [Candidates](#candidates)
- [What is not confirmed](#what-is-not-confirmed)
- [Corrections of December 24, 2026](#corrections-of-december-24-2026)

## What the source is

I read [SuperClaude Framework 4.3.1](https://github.com/SuperClaude-Org/SuperClaude_Framework/tree/ad307ed7640ea8a70a973a97343a766afe711154) on December 12, 2026. The commit dates from December 3. The plugin manifest, Python project and Node package give the same version. The [MIT license](https://github.com/SuperClaude-Org/SuperClaude_Framework/blob/ad307ed7640ea8a70a973a97343a766afe711154/LICENSE) permits changes and distribution with the copyright and permission notice. Separate servers retain their own terms.

The plugin root is `plugins/superclaude/`. The Python root is `src/superclaude/`. Paths to source commands, modes and agents below start at the plugin root unless marked Python. Marketplace paths start at `essentials/dev-essentials/` at `7d90166`. The plugin contains 30 commands, 20 agents, seven mode files, six skill entries, hooks and two server entries. A mode file describes behavior. Its presence does not prove that the client reads it.

## Point table

| Point | Verdict | Place or reason |
| --- | --- | --- |
| Use `commands/sc.md:10–18` as a directory of short command names. | no change | The examples use `/sc:`. The plugin name is `superclaude`. Do not promise that both routes register that alias. |
| Install command files to a user directory. See Python `cli/install_commands.py:23–58,91–120`. | no change | The installer prefers its own commands and copies Markdown files into `commands/sc/`. The repository already distributes a package to each client. |
| Skip existing files unless the user asks for replacement. Python `tests/unit/test_cli_install.py:44–79` covers both choices. | no change | An extra copy can keep old instructions after a package update. Use the existing update path in `docs/installing.md:20–28`. |
| Keep a single text for both delivery routes. | already there | `docs/authoring.md:7` shares the skill files. The source illustrates the cost of copies. Its Python `commands/workflow.md:102` adds an explicit stop. Both versions already exclude implementation. |
| Make planning and execution separate entry points. See `commands/workflow.md:23–28,88–98` and `commands/implement.md:26–31`. | already there | `skills/feature-pipeline/SKILL.md:37–44,64–82` defines the stage order and the stops. |
| Give an agent a task, expected outputs and limits. See `agents/system-architect.md:7–32`. | already there | `skills/subagent-orchestration/SKILL.md:194–208` gives the brief and proof requirements. |
| Activate a persona from tool and role lists at `commands/workflow.md:6–7,36–43`. | no change | The plugin `.mcp.json:2–11` defines Context7 and Sequential Thinking. The brief names more services. I found no proof that the lists provision them. |
| Use file count or resource pressure to select tools. See `modes/MODE_Orchestration.md:5–27`. | no change | A file count cannot establish that two edits are independent. `skills/subagent-orchestration/SKILL.md:30–40` tests independence. |
| Explore options before choosing a plan. See `skills/brainstorm/SKILL.md:10–20`. | already there | `skills/decision-interview/SKILL.md:26–37` resolves facts first and groups open choices. |
| Separate claims from evidence. See `skills/deep-research/SKILL.md:10–25`. | already there | `skills/research-sources/SKILL.md:42–59` and its `references/reader-brief.md` require evidence and a verdict. |
| Require a score of 0.90 before work. See `skills/confidence-check/SKILL.md:28–35,88–97`. | no change | The five weights are 0.25, 0.25, 0.20, 0.15 and 0.15. Missing any one leaves at most 0.85. It is an all-five rule. |
| Score the evidence before an edit. See `skills/confidence-check/confidence.ts:68–119,176–200`. | no change | Two methods return caller flags. True flags alone do not prove a search or a match with the architecture. Python `pm_agent/confidence.py:60–100` is a separate implementation. (corrected on 2026-12-24, see below) |
| Test high and low scores. See Python `tests/unit/test_confidence.py:19–40`. | no change | A correct sum gives no evidence that the forecast predicts defects. No controlled outcome data appeared in those tests. |
| Restore the task and compare the result with the plan. See `skills/pm/SKILL.md:10–39`. | already there | `skills/feature-pipeline/references/checkpoint-protocol.md:50–60,91` keeps the task. A new spec resets the later stage. |
| Report services at startup. See `hooks/hooks.json:3–12` and `scripts/session-init.sh:5–29`. | no change | The script reads Git status and prints service names. It does not test the services or restore the files named by the PM skill. |
| Ask about pending work at stop and inspect edits after writes. See `hooks/hooks.json:14–33`. | no change | The edit prompt asks for fixes. A read-only review must keep its scope. No evidence supports a new prompt on each edit. |
| State test results, uncovered cases and risks. See `agents/self-review.md:11–20`. | already there | `skills/subagent-orchestration/SKILL.md:209–225` calls for a real run and a statement of gaps. `skills/review-loop/SKILL.md:11–29` adds independent review. |
| Record the cause and the proof after a failure. See `skills/troubleshoot/SKILL.md:12–18,28–39`. | already there | `skills/engineering-discipline/SKILL.md:11–25,90–108` requires action and evidence. The source asks for the cause before a retry. A separate skill adds no proven gain. |
| Compress all replies with symbols and abbreviations. See `skills/token-efficiency/SKILL.md:8–19`. | no change | The stated savings lack a paired measure here. A short symbol does not preserve a test command or an open decision. |
| Inference from the mode files. Style and routing leave the approval rules open. | no change | A style choice gives no permission to publish. Keep `skills/work-modes/SKILL.md:32–48` separate from role selection. |

## Candidates

None. The current package uses one source and explicit gates. If a real planning run crosses a boundary, extend the current gate first. A separate persona or scoring skill adds another way to start the same work.

The Claude plugin declares hooks, command files, agents and server launches through `npx`. The Python installer writes to the user profile. I found no equivalent native Codex package in the source tree. Reading a prompt in Codex cannot establish parity for the startup script, tools and stop behavior. Both routes add updates to track. No evidence justifies these writes, service calls or extra context.

If an approved plan runs past its stop, compare the current workflow, a small change to its gate and the isolated command. Give each the same brief, model, tools and writable test tree. Ask for a plan with one unresolved choice. Ask again for the next steps without naming the choice. Fail a run that edits code, calls a service or drops the decision. Record tokens, permissions and time. A gain must survive both forms and preserve the stop on each client. No trial ran.

The comparison gives no reason for an installation.

## What is not confirmed

I compared command copies by bytes. The sets of 20 agent files and seven mode files match across the two main trees. I did not establish the effect of every command difference. I read selected role and mode bodies and the tests above. I did not execute the installer, hooks, clients or server commands. The advertised savings, accuracy and automatic activation remain unproven. The entry at `skills/confidence-check/SKILL.md:2` names itself `Confidence Check`. That label differs from its folder and fails the reference naming rule. I did not test how either client handles it.

## Corrections of December 24, 2026

- Confidence score: the table says that two methods return caller flags. Four of the five methods only return a flag that the caller sets. See [the source](https://github.com/SuperClaude-Org/SuperClaude_Framework/blob/ad307ed7640ea8a70a973a97343a766afe711154/plugins/superclaude/skills/confidence-check/confidence.ts). The fifth takes a flag first, else it looks for a README, CLAUDE.md or docs path, so "no change" stands.

## Related

- [Plugin manifest](https://github.com/SuperClaude-Org/SuperClaude_Framework/blob/ad307ed7640ea8a70a973a97343a766afe711154/plugins/superclaude/.claude-plugin/plugin.json)
- [Claude Code skill and command names](https://code.claude.com/docs/en/skills)
- [OpenAI plugin files](https://developers.openai.com/plugins/build/plugins)
