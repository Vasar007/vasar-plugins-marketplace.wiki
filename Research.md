# Research

This section holds one page for each outside source that the maintainers analyzed for ideas. Each page says what was useful, what was not, and what was done with it.

## Pages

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
| All sources of the run | Report of the November 2026 run and of its task session | [[Research-Run-Report]] |
