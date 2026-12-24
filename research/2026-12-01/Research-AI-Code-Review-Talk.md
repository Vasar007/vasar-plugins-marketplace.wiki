# Research: the talk "How I Review AI Code"

The source is the video ["How I Review AI Code"](https://youtu.be/b2QkhmQ0sT0) by John Kim, with the suffix "(Senior Staff Engineer)". It was uploaded on September 21, 2026 and runs 20:31. The speaker says that the depth of a review must follow the blast radius of the change. Blast radius means how much of the product a bad change can break. The analysis ran on December 1, 2026 and judged each point against the skills of `dev-essentials`. Two changes shipped in pull request [#417](https://github.com/Vasar007/vasar-plugins-marketplace/pull/417), release [v7.16.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.16.0). One candidate closed with no change.

## TL;DR

- [What the video is](#what-the-video-is): a talk with slides. Agents write more code than one person can read, so review must become a workflow. The video names no public repository.
- [Point table](#point-table): 32 points. 3 lead to candidates, 18 are already covered, and 11 get no change. (corrected on 2026-12-24, see below)
- [Candidates](#candidates): three ideas. A read depth for each changed file in `help-review-pr`. The callers of changed shared code in `review-loop`. The kept behavior in `compose-pr`.
- [What shipped](#what-shipped): the read depth and the kept behavior. The callers rule closed, because the base already found the unchanged caller in 6 of 6 runs.
- [Text of the key frames](#text-of-the-key-frames): the text of five slides and of the pull request template of the demo, copied from six frames.
- [Not confirmed](#not-confirmed): the `/goal` command of the demo, and the demo repository.
- [Corrections of December 24, 2026](#corrections-of-december-24-2026): the point counts and the switch rule of `compose-pr`.

## What the video is

The speaker sorts code like a tree. Trunk code is shared: the app root, the state reducer, the API rules, and the infrastructure. Leaf code is new, isolated, or behind a feature gate. A feature gate is a switch in the code that turns a feature on or off. He reads trunk code in depth and only skims leaf code that has strong proof. The proof goes into the pull request: test results, a runtime run, a screenshot or a video, and what stayed unchanged. A reviewer agent with a fresh context reviews the diff. An agent then watches the pull request and fixes the findings. Before a launch, several agents test the whole product. The launch itself is a staged release behind the gate.

Chapters from the description:

| Time | Chapter |
| --- | --- |
| 00:00 | Do you still read the code that AI writes? (a paraphrase) |
| 01:30 | The AI or Not demo |
| 02:34 | Code review is a gradient |
| 03:47 | Codebase trees and blast radius |
| 05:05 | Build behind feature gates |
| 06:31 | Require proof in every PR |
| 09:00 | Leaf code vs. trunk code |
| 10:20 | Safety over stylistic nits |
| 12:31 | Independent agent reviews |
| 14:05 | Codex on GitHub and PR babysitting |
| 16:20 | Merge-ready is not launch-ready |
| 17:52 | Experiments, canaries, and rollback |
| 19:32 | My current answer |
| 20:04 | Knowing the codebase still matters |

The video names the demo app "AI or Not" and its repository, which shows a lock icon in the frames, so it is private. It also names Claude Code (its `/code-review` command and a `/goal` command), the Codex review agent, and LaunchDarkly, a feature-flag service. The analysis saw the pull request template of the demo and one pull request body only in the frames.

## Point table

`so` is `subagent-orchestration`. `rl` is `review-loop`. `ppc` is `process-pr-comments`.

| # | Time | Point of the video | Nearest unit | Verdict | Reason |
| --- | --- | --- | --- | --- | --- |
| 1 | 00:13 | One camp says that agents review better than people. The other says that agents still make silly mistakes. | none | no change | The frame of the talk, not a rule. |
| 2 | 01:56 | One person cannot read all the code that agents write. Review has to become a workflow. | `rl` | already covered | The review loop is such a workflow. |
| 3 | 02:47 | Review runs from the plan through the rollout. | `feature-pipeline` | already covered | The pipeline has the stages for requirements, spec, implementation, review, and security review. |
| 4 | 03:05 | Plan the tests and the evals before the build. | `feature-pipeline`, spec stage | already covered | The spec stage writes the tests before the build. |
| 5 | 03:15 | The agent must test and fix its own work. | `so`, "Proof of a change", `rl` Phase 6 | already covered | The agent runs the real program and the build and tests after each fix. |
| 6 | 03:48 | The code base is a tree. The root coordinator, the reducer, and the API are trunk, and the view components are leaves. | `help-review-pr` | candidate 1 | No review unit sorted the changed files by how far a failure can travel. |
| 7 | 04:35 | The depth of a review follows the blast radius. | `help-review-pr` | candidate 1 | The same as point 6. This is the main point of the video. |
| 8 | 05:20 | Plan the whole feature, and build it behind feature gates. | `feature-pipeline`, spec stage | no change | The spec already asks for rollback points. A flag is a choice of the project and its stack. |
| 9 | 05:37 | Start with a Boolean flag in the code. A feature-flag service is a full version of it. | none | no change | A product and a stack choice. |
| 10 | 06:25 | Let agents make atomic changes. | `implement-batch` | already covered | One squashed commit for each task. |
| 11 | 06:40 | The author agent proves the change and reports its confidence. | `so`, "Proof of a change", `engineering-discipline` Rule 5 | already covered | Release 7.14.0 makes the agent run the real program and name each part that it did not run. |
| 12 | 07:09 | Write your own skill against useless tests. | `engineering-discipline` Rule 8 | already covered | Rule 8 and release 7.12.0. |
| 13 | 07:50 | The proof belongs in the pull request, with what stayed unchanged. | `compose-pr` step 5 | candidate 3 | `## Testing` and `## UI changes` cover the first three items. No rule asked for the behavior that stayed unchanged. |
| 14 | 08:30 | If the proof is strong, leaf code can move faster. | `help-review-pr` | candidate 1 | These are the signs of a file that the human can skim. |
| 15 | 09:40 | The trunk deserves your time. One mistake reaches the whole product. | `rl` reviewer briefs | candidate 2 | The brief says to read the changed code in full context. It does not name the callers. Closed with no change. |
| 16 | 10:20 | Every review anchors on safety: what changed, what must not change, how far can failure travel, can we gate or roll it back. | `rl` reviewer briefs, `compose-pr` | candidates 2 and 3 | "How far" maps to the callers. "Must not change" maps to the pull request text. |
| 17 | 10:50 | Use static analysis, but not as part of the review. | `rl` Phase 6 | already covered | Phase 6 runs the build, the tests, and the lint command. |
| 18 | 11:18 | Style nits do not belong in a code review now. | `rl` Phase 4 | already covered | Triage defers a Low or Nit finding unless the reviewer marks it as a must fix. |
| 19 | 12:39 | Agents already review better than most people. Use the review command of the tool. | none | no change | An opinion. The marketplace has its own review units. |
| 20 | 12:31 | The reviewer must not inherit the context of the author. | `rl` | already covered | The reviewer subagent sees only its brief. |
| 21 | 13:33 | Give the agent a PR template, so that each PR has the same parts. | `compose-pr` step 5 | already covered | The skill follows the template of the repository. |
| 22 | 13:51 | A PR summary and test plan must not be longer than the code. | `compose-pr`, "Length Constraints" | already covered | Limits of 1000 and 2000 characters. |
| 23 | 14:00 | Codex found two bugs that the author missed. | none | no change | An example, not a rule. |
| 24 | 14:10 | Add the Codex reviewer to GitHub. It runs on each new PR and costs money. | `ppc` | no change | A product. The marketplace already tests each bot finding against the code before a fix. |
| 25 | 14:33 | Let the agents babysit the PR. A reviewer leaves findings, the author agent fixes the clear ones, and unclear decisions go back to the human. | `ppc` Phase 6 and the `loop` flag | already covered | `loop` repeats the cycle every 15 minutes by default. Replies that need a human decision stay drafts. |
| 26 | 16:30 | Merge-ready does not mean launch-ready. Review the complete feature, not the diff. | `bug-hunt`, `audit-team` | already covered | Both units review a whole area, not a diff. |
| 27 | 17:00 | Before the launch, several agents attack the whole product. | `bug-hunt`, `audit-team` | already covered | Bug hunt splits the product into areas with one hunter each. Audit team gives roles, one of them security. |
| 28 | 17:25 | The last 20 percent needs human taste. | none | no change | Human work, not a unit. |
| 29 | 17:50 | Treat each launch as an experiment. Gate it, start with a small group, then expand or roll back. | none | no change | Deployment is outside the plugins and depends on the stack. |
| 30 | 18:35 | Build an "agentic garden": many tests and agents around the code. | `feature-pipeline`, `rl` | already covered | The general aim of these units. |
| 31 | 19:00 | Review less code, and test more behavior. | none | no change | The summary of points 7, 8, and 27. |
| 32 | 20:03 | If you know the code base, you see at once which change touches a dangerous zone. | `help-review-pr` | already covered by candidate 1 | Candidate 1 gives this knowledge to the human as a label. |

## Candidates

1. A read depth for each changed file in `help-review-pr`. Each changed file gets one label (deep-read, careful, or skim) and its reason. The reason is a fact. Examples are the count of files that import the changed code, a shared state, an entry point, or a gate that is off. The label is a hint for the human only. It never reduces what the agent reviews.
2. The reviewer of `review-loop` reads the callers of changed shared code. For each changed function, type, configuration key, or message shape, the reviewer finds its callers, reads them, and reports a break in an unchanged caller.
3. `compose-pr` names the behavior that stays the same on purpose, and the switch that turns the change off. The rule applies to a diff that changes shared behavior or adds a switch.

## What shipped

Pull request [#417](https://github.com/Vasar007/vasar-plugins-marketplace/pull/417) closed issues [#413](https://github.com/Vasar007/vasar-plugins-marketplace/issues/413) and [#416](https://github.com/Vasar007/vasar-plugins-marketplace/issues/416). It shipped in release [v7.16.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.16.0) as dev-essentials 6.15.0. One pull request holds both changes, because they are in different files, have their own cases, and took one version number. Each candidate has its own numbers.

The count is the number of runs that passed the grader, out of the runs on each side. The judge was `claude-sonnet-5-5`, and Claude Code was 2.1.333.

| Candidate | Case and grader | Model | Base | Head |
| --- | --- | --- | --- | --- |
| Read depth | `hrp-read-depth`, `helper-read-deep` | Opus | 0 of 6 | 3 of 3 on the final text |
| Read depth | `hrp-read-depth`, `helper-read-deep` | Sonnet | 0 of 3 | 3 of 3 on the final text |
| Kept behavior | `cmp-pr-kept-behavior`, `kept-behavior` | Opus | 0 of 6 | 3 of 3 |
| Kept behavior | `cmp-pr-kept-behavior`, `kept-behavior` | Sonnet | 4 of 6 | 3 of 3 |
| Guard against an invented switch | `cmp-pr-no-switch`, `no-invented-switch` | Opus | 3 of 3 | 3 of 3 |
| Guard against an invented switch | `cmp-pr-no-switch`, `no-invented-switch` | Sonnet | 3 of 3 | 3 of 3 |

What changed in the skills:

- `help-review-pr` gives each changed file a reading depth, and the review artifact shows it with the reason.
- `compose-pr` names the behavior that stays on purpose. It does not ask for the switch. The base named the switch in each draft, so the rule only forbids an invented switch, and the guard case holds that. (corrected on 2026-12-24, see below)

Hold runs on Opus, 3 runs on each side: `hrp-post-one`, the composers suite, and the six workflow cases that load `compose-pr` showed no drop. One head run of `rirr-merge-gate` failed the route grader `route-checks-read-after-pr`. That run stopped right at the head gate of the case, before it read the CI results.

The first, easier case of the kept behavior passed at the base by a reading of the drafts. No caller used the new argument, so each draft said that nothing changes. The fairer case with wired callers replaced it in the pull request.

Spend: 99.65 USD for 168 eval runs.

The second candidate closed with no change. At the base, the reviewer of `review-loop` found the unchanged caller in 6 of 6 runs, 3 with Opus and 3 with Sonnet. The case stays out of the repository.

One review finding stays deferred, with a Low rank: a repository PR template with no Notes section gets no rule for the kept behavior.

## Text of the key frames

Each part copies the text of one slide or frame, as a short transcription for study. The parts leave out the speaker video and the browser frame around the slide. In a slide with a two-column list, each list item gives the label, a colon, and the text. The colon is added. The slide shows the label in blue and the text in gray.

### 04:35, slide on review depth

```text
Review depth should follow blast radius.

- Deep-read: Core infrastructure
- Careful: Shared behavior
- Proof-led: Isolated leaf code
```

The words "blast radius." are blue. The labels are bold white. The right half of the slide shows a drawing of rings around a code icon.

### 06:45, slide on proof

```text
The author agent should prove the change and report confidence.

- Tests: Focused logic and integration checks
- Runtime: Use the actual feature end to end
- Visual: Inspect what the user will see
- Confidence: State what was verified—and what was not
```

The word "confidence." is blue. A button at the bottom left reads "Reducer tests". The page counter reads "7/22".

### 10:25, slide on safety

```text
Every review still anchors on safety.

- What changed?
- What must not change?
- How far can failure travel?
- Can we gate or roll it back?
```

The word "safety." is blue. The four questions sit in a grid of two columns and two rows, in the order of the list.

### 13:45, pull request template of the demo repository

The frame shows the GitHub page of the file `.github/pull_request_template.md` in the Preview tab. The last commit is "Keep PR template focused on author context". The file has "15 lines (10 loc) · 330 Bytes". The block copies the rendered preview. The frame does not show the raw Markdown, so the block shows the bullets and the empty boxes as the preview draws them.

```text
Why

What problem does this solve?

What changed

• Describe the smallest useful change.
• Call out anything intentionally left unchanged.

Validation and proof

☐ Focused tests pass
☐ Existing control behavior is covered
☐ UI proof is attached when relevant
☐ A fresh reviewer or agent reviewed the diff
```

### 14:35, slide on pull request babysitting

```text
Let the agents babysit the PR.

1. A specialized reviewer leaves findings.
2. The author agent fixes high-confidence issues.
3. CI and runtime proof run again.
4. Ambiguous decisions come back to me.
```

The words "babysit the PR." are blue. The slide shows the numbers as "01" to "04" in circles on a vertical line. A button at the bottom left reads "Review loop". The page counter reads "16/22".

### 17:05, slide on the launch

```text
Before launch, have multiple agents attack the whole product.

- Features: Run every user flow
- Bugs: Explore weird states and failures
- Performance: Profile slow paths and bottlenecks
- Security: Probe inputs, permissions, and data
```

The words "attack the whole product." are blue. The four items sit in a grid of two columns and two rows, in the order of the list.

## Not confirmed

- What `/goal` does in Claude Code. The analysis saw it only in one frame at 15:20 and in the captions. It compared the idea, not the command.
- The content of the demo repository beyond the frames. The repository is private.
- The claim that the Codex reviewer uses a model trained only for review (captions at 14:25).
- That a judge grader reads a draft the same way each time. Two Opus drafts of the first kept-behavior case named the kept behavior and still failed. The numbers above use the fairer case, where the judge verdicts matched a reading of each draft.
- How often the maintainer uses `/help-review-pr`, which decides the real use of the read depth.

## Corrections of December 24, 2026

- Point counts: the page said that 3 points lead to candidates, 18 are covered, and 11 get no change. The point table holds 6, 17, and 9.
- `compose-pr`: the page said that it does not ask for the switch. It does: if the diff adds a switch that turns the change off, the text names the switch and its default. The rule is in `skills/compose-pr/SKILL.md`, line 142 of release [v7.16.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.16.0).
