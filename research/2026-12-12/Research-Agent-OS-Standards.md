# How Agent OS selects project standards

## Summary

Keep the project rules in their current files. Agent OS has a useful way to select them. A second index adds work without a proven gain.

[Source](#what-the-source-is)

[Units](#units-and-evidence)

[Points](#point-table)

[Candidates](#candidates)

[Installation](#installation-and-maintenance)

[Limits](#what-is-not-proven)

[Related](#related)

## What the source is

I read [buildermethods/agent-os](https://github.com/buildermethods/agent-os/tree/e892e61d322759165e7d9173e92c1010406c9f4d) on 2026-12-12 at `e892e61d322759165e7d9173e92c1010406c9f4d` (3.0 in `config.yml:1`, commit dated 2026-10-07).
The [MIT license](https://github.com/buildermethods/agent-os/blob/e892e61d322759165e7d9173e92c1010406c9f4d/LICENSE) permits changes and distribution. Keep the copyright and permission notices in copies or substantial portions. The copyright line names 2025 CasJam Media LLC (Builder Methods). This analysis uses new words.

Agent OS asks which local conventions matter for a feature. It saves the answers with the plan. It uses project examples and optional product documents.

### Units and evidence

The five commands live under `commands/agent-os/`. The table uses their file names without `.md`.

- `discover-standards` finds unusual patterns and asks why they exist.
- `index-standards` lists the available rules.
- `inject-standards` selects rules for a conversation, skill or plan.
- `plan-product` describes the mission, roadmap and tools.
- `shape-spec` collects examples and prepares a folder for the plan.

I compared the commands with `scripts/project-install.sh`, `scripts/sync-to-profile.sh`, the default profile tree and the configuration.

## Point table

Marketplace paths start at `essentials/dev-essentials/`. Here `F` means `skills/feature-pipeline/`. Its stage names refer to files under `F/stages/`.

| Point and source line | Verdict | Place or reason |
| --- | --- | --- |
| Prefer unusual local practices. See `discover-standards:39–48`. | no change | The feature stage needs binding rules even where the framework already follows them. |
| Require a decision before recording a pattern. See `discover-standards:70–86`. | already there | `skills/promote-conventions/SKILL.md:3–10` takes an approved selection. It covers the decision to adopt a convention. |
| Confirm one rule at a time. See `discover-standards:86–97`. | no change | The interview already groups independent decisions. A separate stop per rule adds turns. |
| Rebuild an index from additions and removals. See `index-standards:25–64`. | no change | A script can compare paths. No second index needs maintenance here. |
| Select from short descriptions or explicit names. See `inject-standards:59–92,243–276`. | no change | `F/references/setup.md:65` supplies the project context. No measured omission calls for another selector. |
| Choose a link or a frozen copy. See `inject-standards:131–142`. | no change | A second copy can go stale. The stages already read the named guidance. |
| Collect mission, roadmap and stack. See `plan-product:41–123`. | no change | Product discovery exceeds the scope of one approved feature. |
| Require a host planning mode. See `shape-spec:11–23`. | no change | This adds a client constraint to ordinary Markdown work. |
| Find similar code. See `shape-spec:42–75`. | already there | `requirements.md:46–81` covers relevant links and similar patterns. |
| Read the selected rules before planning. See `shape-spec:92–108`. | already there | `spec.md:42–44` names project guidance and testing docs. |
| Save a plan package before implementation. See `shape-spec:125–144`. | already there | `F/references/stage-launch.md:23–26` assigns the required files to each stage. |
| Copy profile standards into projects. See `scripts/project-install.sh:164–175,224`. | no change | Local files can diverge from the shared profile. The installer asks about replacement. |

## Candidates

None. A fair control gives both planners a relevant project rule, a similar but unrelated rule and a sample that predates the rule. Compare the chosen rule, wrong exclusions, extra questions and context size. A repeatable missed rule must precede any trial.

## Installation and maintenance

The Bash installer writes to `.claude/commands/agent-os` at lines 388 to 407. I found no matching Codex output there. A manual port needs new tests for questions and paths. A direct installation adds profile sync, project files and an index. Prefer the existing guidance step. Neither a new unit nor a copy removes that cost.

The comparison uses the [Claude Code guide](https://code.claude.com/docs/en/skills) and the [Codex guide](https://developers.openai.com/codex/skills/). I inspected files only. No installation or model test proves a gain.

## What is not proven

I did not test profile inheritance, a shell installation, the editor workflow or other clients. I read selected installer branches. I did not assess the GitHub administration files. The source offers no matched result for the comparison above.

## Related

See the [marketplace at the comparison revision](https://github.com/Vasar007/vasar-plugins-marketplace/tree/7d901666ac70ecc26060c3124479aa1d9cded266/essentials/dev-essentials).
