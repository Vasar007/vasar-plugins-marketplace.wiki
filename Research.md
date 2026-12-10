# Research

This section holds one page for each outside source that the maintainers analyzed for ideas. Each page says what was useful, what was not, and what was done with it.

The pages are in groups. Each group has the start date of its research run as its name. In the wiki repository, the pages of a group are in the folder `research/<date>/`. The address of a page does not change with its folder.

## Run report

| Source | Result | Page |
| --- | --- | --- |
| All sources of the runs | Report of the November 2026 run with its task session. It also covers the runs of December 1 and December 9, 2026, and the two sessions of December 10, 2026 | [[Research-Run-Report]] |

## 2026-12-10

| Source | Result | Page |
| --- | --- | --- |
| Eight public units that research outside material or interview the user | `research-sources` and `decision-interview` shipped as new skills of `dev-essentials`. Issues #447 and #448, pull request #451, release v7.29.0. | [[Research-Public-Research-And-Interview-Skills]] |
| Eight public units that prepare a meeting or write its follow-up | The new plugin `meetings` with the skill `prepare-meeting`. Issue #449, pull request #450, release v7.28.0. The three candidates did not ship, because the runs with no skill passed them. | [[Research-Public-Meeting-Preparation-Skills]] |
| The question: a workflow note or a skill, for the three new units | A skill for each unit. The gain is large for `decision-interview` and `prepare-meeting`, and smaller for `research-sources`. | [[Research-Skill-Or-Workflow-Note]] |
| The repository `mattpocock/skills`, the skills of one engineer | No change. C1, a stop on an uncommitted change for `review-loop`, closed with no paid run. | [[Research-Skills-Of-One-Engineer]] |
| The repository `obra/superpowers`, a skill framework and development method | No change. The source gave no candidate. | [[Research-Development-Method-Framework]] |
| The repository `garrytan/gstack`, its review, QA, and ship skills | `help-review-pr` reads each issue that a pull request closes. Issue #444, release v7.26.0. The candidate for a test run with no test closed with no paid run. | [[Research-Review-QA-And-Ship-Skills]] |
| The repository `agent-skills` by Addy Osmani, the skills for the life of a change | A trigger case and a new first sentence of `when_to_use` for `engineering-discipline`, Issue #442, pull request #446, release v7.27.0. The script for a test that a diff made easier closed with no paid run. | [[Research-Change-Lifecycle-Skills]] |
| The repository `compound-engineering-plugin` and a video on an agent that rewrites its own rules | Rule 9 of `engineering-discipline` proves a new guard and proposes a pointer at it, Issue #443, pull request #446, release v7.27.0. | [[Research-Compound-Loop-And-Self-Written-Rules]] |

## 2026-12-09

| Source | Result | Page |
| --- | --- | --- |
| The post by @poteto on tools over rules, its talk, and an audit prompt | `engineering-discipline` gets Rule 9, which proposes a guard after a repeated correction. A repository test parses the frontmatter of each unit. The audit unit closed with no change. Release v7.24.0. | [[Research-Tools-Over-Rules-Post]] |
| Three skills that remove the marks of AI text from prose | No change. Five points for the linter of the outside plugin `simple-english` stay on the page, and the maintainer posted no upstream issue. | [[Research-Prose-Slop-Skills]] |
| Four scanners for the marks of AI work in code | A script holds the search list of Rule 3 of `engineering-discipline`. It shipped with Rule 9 in release v7.24.0. | [[Research-Code-Slop-Scanners]] |
| The rule file `andrej-karpathy-skills` and the reply skill `caveman` | No change. Neither source gave a candidate for the marketplace. | [[Research-Agent-Rule-File-And-Terse-Output]] |
| The post `Unhobbling agent harnesses` on anti-patterns | No change. C1, the prompt audit of Claude Code, closed after a read-only audit. | [[Research-Agent-Program-Anti-Patterns-Post]] |
| Two X articles on agent automation | With a request to keep the merge, the finish steps read the merge gate and never merge. Issue #440, release v7.25.0. One known limit on Claude Sonnet 5.5. | [[Research-Agent-Automation-Posts]] |
| The LangChain post "Building Persistent Agents" | No change. C1, a question about facts that contradict each other, closed at the base probe. | [[Research-Persistent-Agents-Post]] |
| The research, plan, implement method of one team and its guide for agent programs | No change. The sources gave no candidate. | [[Research-Research-Plan-Implement-Method]] |
| The repository of skills for context engineering | No change. The source gave no candidate. | [[Research-Context-Engineering-Skills]] |

## 2026-12-01

| Source | Result | Page |
| --- | --- | --- |
| The repository `romulorgc/occam`, a hook and a skill for model routing | After a fall short at `high`, the ladder moves a step to the next model at `medium`, and `xhigh` needs the word of the user or of a skill. A `PreCompact` hook keeps check results and unproved facts in the summary of a compaction. The self-test rule closed after a base probe. | [[Research-Occam-Model-Routing]] |
| The article "Автор «Чистого кода» выпустил бесплатный скилл для ИИ-агентов" and the repository `unclebob/ub-mode` | `engineering-discipline` gets three test rules. See a new test of a bug fix fail. See a new test fail against one changed line. Pin the behavior before a refactor. | [[Research-Clean-Code-Skill]] |
| The articles "Test F.I.R.S.T." and "TDD guided by ZOMBIES" | The reviewer brief of `review-loop` tells a read-back test from a test that calls the code. | [[Research-Unit-Test-Notes]] |
| The video "The Joy of coding is Gone \| Prime Reacts" and its view of state machines | A code flow map in one fixed form, on request. The first probe closed with no change, and the second probe found a gap. Release v7.21.0. | [[Research-State-Machine-View-Video]] |
| The video "How I Review AI Code" by John Kim | `help-review-pr` gives each changed file a reading depth, and `compose-pr` names the behavior that stays on purpose. | [[Research-AI-Code-Review-Talk]] |

## 2026-11-27

| Source | Result | Page |
| --- | --- | --- |
| The post "How the Claude Code team thinks about verification" | If the input or the session holds no test result, the `## Testing` section of `compose-pr` claims no test run. A final report names a missing smoke run or integration test. | [[Research-Verification-Post]] |
| The docs page "Multiagent orchestration" of Managed Agents | A unit of a fan-out with no report gets one more try and is then named as not covered. A workflow run of `review-loop` keeps its triage before the fix. | [[Research-Multiagent-Orchestration-Docs]] |
| The post "A practical guide to shipping with Claude Code" | `process-pr-comments` acts only on the comments of trusted logins, and it lists a repeated review point as a rule candidate. A workflow run fixes a fixable cause of a failed merge gate. | [[Research-Shipping-With-Claude-Code-Post]] |
| The article "How Uber Evals 1 Million Agent Skill Invocations a Month" by Uber Engineering | No change. Its one candidate, a line in the final report for a defect of a plugin unit, showed no gap in a base probe. | [[Research-Uber-Engineering-Post]] |
| The video "I Maintain T3 Code. Please Stop Shipping AI Slop." and its repository | `compose-pr` follows the PR template of the repository, and it asks for images and a video for a UI change. The title rule of the finish steps is back as a guard. | [[Research-Video-Stop-AI-Slop]] |
| The video "The Home Repo: The effortless multi-repo agent setup" | No change. The plugins already solve the problem in another way. | [[Research-Video-Home-Repo]] |
| The video "Claude Just Changed Prompting Forever (You Need To Do THIS)" | No change. An earlier research already shipped its points. | [[Research-Video-Prompting-Changed]] |
| The video "How to Prompt Claude Fable 5.2 [Anthropic's Own Guide]" | No change. The eval runs on the newer model show no gap. | [[Research-Video-Prompting-Fable-Guide]] |
| The video "Fable 5.2 or Opus? When to use each model in Claude Code" | No change. The model rules of `subagent-orchestration` already match it. | [[Research-Video-Fable-Or-Opus]] |
| The video "Everything You Know About Skills IS OUTDATED" | No change. An earlier research already shipped its points. | [[Research-Video-Skills-Outdated]] |
| The video "5 GitHub Repos: Agent Skills for Design, Security and Fewer Tokens (Nov 2026)" | No change. No repository gives a new unit or a change of a unit. | [[Research-Video-Five-Skill-Repos]] |
