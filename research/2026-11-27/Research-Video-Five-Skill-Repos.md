# Research: the video on five skill repositories

The source is the video ["5 GitHub Repos: Agent Skills for Design, Security and Fewer Tokens (Nov 2026)"](https://www.youtube.com/watch?v=XeTJL6K4axM) by Can Onurer, uploaded on November 11, 2026. The analysis ran in November 2026. The video is a secondary source, so the analysis read the README of each repository and judged the repository itself. No repository gives the marketplace a new unit or a change of a unit.

## Summary of the source

The video shows five repositories. Each one is a skill for a coding agent, not an app. [taste-skill](https://github.com/Leonxlnx/taste-skill) (MIT) builds a company website and tests it in a browser at several screen widths. [archify](https://github.com/tt-a1i/archify) (Apache-2.0) draws an interactive diagram in one HTML file. [agent-skills](https://github.com/addyosmani/agent-skills) (MIT) gives a workflow from spec to ship. Each of its skills has a table of excuses that the agent must not use. The [security audit skill](https://github.com/cloudflare/security-audit-skill) of Cloudflare (MIT) hunts for security bugs in six phases. A fresh agent tries to disprove each finding, and one run finds about half of the bugs that repeated runs find. [caveman](https://github.com/JuliusBrussee/caveman) (Apache-2.0) makes the agent reply in very short sentences, and its proxy shrinks tool output.

## What was useful

No point became a candidate. The marketplace already has a unit for each job that its users meet. The rules for new units in `CLAUDE.md` (corrected on December 24, 2026, see below) say to search the existing units for the same job first. They also say to drop a unit that does not beat the run without it.

## What was not useful

| Id | Point | Reason |
| --- | --- | --- |
| GR1 | taste-skill builds company websites with a browser test. | No user of the marketplace builds marketing websites. `create-html-artifact` makes review pages, which is another job. |
| GR2 | archify draws an interactive diagram in one HTML file. | `create-html-artifact` already draws mermaid diagrams in one HTML file and tests them offline. No issue shows a need for clickable nodes. |
| GR3 | Install a skill by asking the agent to read a text file from the repository. | The marketplace installs through `/plugin` only. A remote text file can change after a person reads it. (corrected on December 24, 2026, see below) |
| GR4 | agent-skills gives a workflow from spec to ship. | `feature-pipeline`, `implement-task`, and `review-loop` already have this job, with more gates. |
| GR5 | Each skill lists the excuses that the agent must not use. | `engineering-discipline` already names the excuses, for example "pre-existing failure", with the reason and the action. (corrected on December 24, 2026, see below) |
| GR6 | A command with the name of a built-in command needs the plugin prefix. | No command or skill of the marketplace has the name of a built-in command. |
| GR7 | The agent that tests a finding is never the agent that found it. | `bug-hunt` already sends each finding to a separate verifier agent, which tries to refute it and gives one verdict. |
| GR8 | Run the audit more than once. | A later round of `bug-hunt` reads the earlier report as known issues and reports only new findings. |
| GR9 | The audit runs target code only in a sandbox with no network. | `bug-hunt` runs no code of the project, so it needs no sandbox. (corrected on December 24, 2026, see below) |
| GR10 | caveman makes the replies short and saves tokens. | By the README, the caveman rules save about 3 percent more output tokens than the line "Answer concisely", and they add input tokens. A plain rule gives almost the same result. |
| GR11 | caveman shrinks logs and test output with a local proxy. | A proxy is a tool, not a unit. Agents such as `test-runner` already keep large output out of the main context. |

## What was done

Nothing, because no point became a candidate.

## Not confirmed

- The analysis read each README through a tool that summarizes the page. It did not clone the repositories or read their skill files.
- The analysis did not read the blog post of Cloudflare that the video description links.
- The figure "about half" and the caveman token numbers are the measurements of each project. No other source confirms them.
- The analysis did not view the frames of the video, because the README of each repository settles each point.

## Corrections of December 24, 2026

- GR9: the page said that `bug-hunt` runs no code of the project. By default it builds and runs the project on snapshot copies in work folders, with no sandbox and no block of the network. The source is the [input list](https://github.com/Vasar007/vasar-plugins-marketplace/blob/main/essentials/dev-essentials/skills/bug-hunt/references/inputs-and-meta-plan.md). The verdict stays: the user picks the repository, and `--experiments=no` stops each run of its code, so use it for a repository that you do not trust.
- GR3: the page said that the marketplace installs through `/plugin` only. Release 7.31.0 added Codex, so it installs through the plugin commands of Claude Code and Codex.
- GR5: release 9.2.0 cut the words "pre-existing failure". Rule 1 of `engineering-discipline` now quotes "It failed before my change".
- Rules for new units: the repository has no `CLAUDE.md` now, and these rules are in `AGENTS.md`.
