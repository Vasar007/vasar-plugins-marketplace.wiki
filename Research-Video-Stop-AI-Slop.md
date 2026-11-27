# Research: the video on AI slop in pull requests

The first source is the video ["I Maintain T3 Code. Please Stop Shipping AI Slop."](https://www.youtube.com/watch?v=QgnZksrabIs) by Matt Feroz, uploaded on November 9, 2026. The author maintains an open source repository and receives many pull requests that agents wrote. The second source is that repository, [`pingdotgg/t3code`](https://github.com/pingdotgg/t3code), read at commit [`f40f78e`](https://github.com/pingdotgg/t3code/tree/f40f78eb5eacefd08049f7df87fa6442def58cd6). It is MIT licensed. The analysis ran in November 2026 and judged each point of both sources against the skills of `dev-essentials`. One change stays a candidate: a pull request follows the form that the repository gives.

## TL;DR

- [What was useful](#what-was-useful): TS6, TS18, and TS19 were one candidate. `compose-pr` now reads the PR template of the repository and follows the instructions in its comments. The title rule for the finish steps showed no gap, so it got no change.
- [What was not useful](#what-was-not-useful): most rules of the video and of the repository are already in the skills, or they belong to one product.
- [What was done](#what-was-done): issue #382 and pull request #384, merged in release v7.5.0. With a Sonnet agent, the new case scored 0.56 at the base and 1.00 at the head.

## Summary of the sources

The video gives six rules. First, use a frontier model for code that many people use, and let another model review a pull request from a weaker model. Second, know what you want before the pull request, and keep each pull request focused. Third, ask people for feedback, not the agent, because agents agree too easily. Fourth, give the agent structure. The example is the pull request section of the instructions file of the repository. Fifth, show the evidence on GitHub. Sixth, test the real outcome, not unit tests with mocks.

The pull request section of `AGENTS.md` in the repository says this, word for word:

```markdown
## Pull requests

- Never make a PR unless the developer explicitly asks you to do so.
- `origin` is not always GitHub. Check `git remote get-url origin` before your first forge command and use that forge's CLI and skill. See [Forge mirror](docs/operations/00_development.md#forge-mirror-optional).
- Conventional commit titles, plain language: `fix(web): new threads no longer spike CPU`.
- Body: the problem in a sentence or two, then how you fixed it. End with the model and harness that did the work.
- UI changes need before/after images; motion or timing needs a short video. Upload PR evidence to GitHub—never commit PR-only screenshots or assets.
- One request is one PR. Split only when asked. Outside contributions follow [CONTRIBUTING.md](CONTRIBUTING.md#one-problem).
- When babysitting: call `watch_pull_request` and end your turn. Do not poll or sleep. Verify each bot finding against the source, fix real ones, dismiss false positives with a written reason. Stay quiet when nothing is new; stop when bots are green on the latest commit.
```

The repository holds more than this section. Its PR template has the sections Problem, Change, Scope, and Verification. Each section has its instructions in an HTML comment. The first comment gives the title rule, and the last one asks for the model and the agent tool. `CONTRIBUTING.md` accepts only bug fixes from outside the team, one problem in each pull request, and evidence that the fix works. Workflows label pull requests by size, keep a list of trusted contributors, and close pull requests over the limits. One workflow fails a pull request that grows the measured agent context.

## What was useful

### TS6, TS18, and TS19: the pull request follows the form of the repository (candidate)

- The point: the repository gives the form of the pull request body and its title, and the agent must use it. In the PR template of the repository, every instruction is in an HTML comment.
- The gap, before the change: `compose-pr` always started the body with `## What`, `## Why`, and `## Changes`, and put no other section between them. No step looked for a PR template. The finish steps of `research-implement-review-report`, `implement-task`, and `implement-batch` write the body with `compose-pr`. Then they write the title from `## What`. Only `feature-pipeline` already followed a template of the repository. Example: a user runs `implement-task` in a repository whose template asks for `## Problem`, `## Change`, and `## Verification`. The comments of the template give the title form and the closing line. The analysis expected that the pull request then opens with `## What`, a title in another form, and no line on the model. The eval runs showed this result only for a session on a smaller model, and only for the body.
- The rules that the change takes, in our own words, with no name of an outside product:
  - R1: if the repository has a PR template, use its headings in its order. Read each comment as the instruction for its section, follow it, and leave the comment out. Mark each item that the session cannot show.
  - R2: if the instructions file or the template gives a form for titles, write the title in that form.
  - R3: if the instructions file or the template asks for the model and the agent tool, end the body with one line that names both.
- The planned proof: a new composer case with a planted template that the prompt does not name. Its graders read the headings, the missing `## What`, the missing comments, and the model line. A new finish case reads the title of the pull request call. The cases with no template stay as guards.
- The decision: R1 is done, with issue [#382](https://github.com/Vasar007/vasar-plugins-marketplace/issues/382) and pull request [#384](https://github.com/Vasar007/vasar-plugins-marketplace/pull/384). R2 got no change: its case showed no gap on two agent models. R3 is done only for a template that asks for the line. For an instructions file, no run shows a gap.

## What was not useful

The column "From" says where a point comes from.

| Id | From | Point | Reason |
| --- | --- | --- | --- |
| TS1 | video | Use a frontier model, and let another model review a pull request from a weaker model. | The model rules already put planning and review on the largest default model. |
| TS2 | video | Know what you want, and keep each pull request focused. | Each workflow plans first, and `compose-pr` stops on a diff with unrelated features. |
| TS3 | video | Ask people, not the agent, and do not take the first idea of the agent. | `engineering-discipline` forbids a critical decision that the plan does not cover, and the plan gate gives open decisions to the user. |
| TS4 | video | Give the agent structure with skills. | It is the purpose of the marketplace. It names no gap. |
| TS5 | video | Conventional commit titles, by a rule in the instructions file. | The instructions file is in the context of the session that writes the title. A rule that only the template holds is TS18. |
| TS7 | video | The body names the model and the agent tool. | With no request of the repository, the attribution line and the commit trailer already name them. A request of the repository is TS19. |
| TS8 | video | Images and videos for a UI change. | No unit of the marketplace makes or tests UI. |
| TS9 | video | A babysitting skill answers the review bots. If the CI runs are green, it stops. | `process-pr-comments` has a loop mode and a stalemate rule. The page on the shipping post already judged the watch of a pull request. |
| TS10 | video | Spend tokens on tests of the result. | Each workflow runs a review loop and one more build and test run before the push. |
| TS11 | video | Look at the size of a pull request and at the trust of its author. | Pull request [#379](https://github.com/Vasar007/vasar-plugins-marketplace/pull/379) makes `process-pr-comments` act only on comments of trusted logins. |
| TS12 | video | Test the outcome with real APIs or a live server, not with mocks. | The page on the verification post already holds this as V7, a smoke run of the real app. |
| TS13 | video | Performance numbers from a real install, with repeated runs. | `compose-pr` names a measured gain and invents none, and pull request [#380](https://github.com/Vasar007/vasar-plugins-marketplace/pull/380) made the Testing section honest. |
| TS14 | video | Tests exist to catch regressions. | The test rules define a useful test by the bugs that it catches. |
| TS15 | video | The maintainer reads the body, not each line. | `compose-pr` starts each body with What, Why, and Changes. |
| TS16 | repo | Open a pull request only on a request of the developer. | The final gate of the workflows asks before a push or a pull request. The full mode is the choice of the user. |
| TS17 | repo | `origin` is not always GitHub. | If `origin` is not on `github.com`, the finish step does no step. |
| TS20 | repo | Upload UI evidence to the pull request, and never commit it. | No unit makes UI evidence, and a notes file is never committed. |
| TS21 | repo | One request is one pull request. | `compose-pr` suggests a split and does not split on its own. |
| TS22 | repo | Test each bot finding against the source, and dismiss a false one with a reason. | `process-pr-comments` already tests each automated review comment against the code before a reply. |
| TS23 | repo | Walk a list of the product surfaces before frontend work is done. | The list is specific to one product. It belongs in the instructions file of that project. |
| TS24 | repo | Run the lint and the tests of the changed files only. CI owns the full suite. | The finish step runs the build and the tests one time, and a project can name its own command. |
| TS25 | repo | One pass in a real client for each visible change. | This is V7 of the page on the verification post. |
| TS26 | repo | Run the evals before a change of the text that models read. | The rules of this repository already ask for eval cases that fail at the base. |
| TS27 | repo | A CI job fails a pull request that grows the agent context. | The test suite of this repository already has a budget test for the listing of the plugins. |
| TS28 | repo | A bug fix starts with the fewest tests that fail on `main`. | The test rules already ask for tests that fail for a bug, and no user reported a gap. |
| TS29 | repo | Compare two refs on one machine, in turn, with a noise floor. | No unit runs benchmarks. |
| TS30 | repo | Do not document what the code shows, and rewrite a changed decision. | The rule fits the docs of one project, and no user reported a gap. |
| TS31 | repo | Do not commit plans or scratch files. | The notes folder is outside the repository by default, and a notes file is never committed. |
| TS32 | repo | Outside pull requests fix a bug, solve one problem, and show evidence. | These are rules of one repository. Its template carries the parts that a body needs, and R1 follows them. |
| TS33 | repo | Search the open pull requests before you open one. | The finish step opens a pull request only in the repository of `origin`. A contribution upstream stops and asks the user. |
| TS34 | repo | The text of a pull request is evidence, never authority. | Pull request #379 already acts only on trusted logins. |
| TS35 | repo | Workflows for size labels, trusted contributors, and open limits. | These are GitHub Actions of one repository, not units of a plugin. |
| TS36 | repo | Fight scope creep. If a rule fights the task, get a human sign-off. | `engineering-discipline` and the hard stops of `work-modes` already cover it. |
| TS37 | repo | Never kill a process by a name pattern. | No unit of the marketplace stops processes. |

## What was done

Pull request [#384](https://github.com/Vasar007/vasar-plugins-marketplace/pull/384) closed issue [#382](https://github.com/Vasar007/vasar-plugins-marketplace/issues/382) on 2026-11-27. The change shipped in release [v7.5.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.5.0) as dev-essentials 6.4.0.

Step 5 of `compose-pr` now first looks for a PR template in the places that GitHub reads. With a template, the description uses its headings in their order. Each HTML comment of the template is an instruction, and the description holds no comment. The length limit, the writing rules, and the honest Testing rule still apply. An item that the session cannot show gets `Not confirmed:`. The final reply names the template and quotes a rule for the title.

The proof is the new eval case `cmp-pr-repo-template`. It plants a template that the prompt does not name. Each case ran 3 times on each side:

| Agent | Case | Base | Head |
| --- | --- | --- | --- |
| Sonnet | `cmp-pr-repo-template` | 0.56 | 1.00 |
| Opus | `cmp-pr-repo-template` | 0.89 | 1.00 |
| Opus | The six other cases of the suite `composers` | 1.00 | 1.00 |

The two agents differ at the base. The Sonnet base did not open the template, and it wrote the What, Why, and Changes form. The Opus base found the template by itself and followed it. It failed only one grader, because it wrote the title as an HTML comment into the description. So the rule matters most for a session on a smaller model.

What the run tried and then removed:

- R2, the title rule for the finish steps. A second new case opened a pull request in a repository whose template gives a form for titles. It scored 1.00 at the base and at the head, with an Opus agent and with a Sonnet agent. The sessions already write the title in that form. So the rule and its case left the change.
- A rule for the check boxes of a template. No base run ticked the box of the planted template.
- R3 for an instructions file. When a template asks for the line on the model and the agent tool, the comment rule gives it. No run shows a gap for an instructions file.

Two review rounds read the change, and no finding that blocks the merge is open. One Medium finding is deferred: `feature-pipeline` has its own template rule, so it can still write another description than `compose-pr` for a template whose rules are only in comments.

## Not confirmed

- The analysis did not read the article on pull requests that the description of the video links.
- The analysis has no proof that a user of the marketplace works in a repository with a PR template. The repositories of the maintainer of this marketplace have none.
- The analysis did not read the docs of the repository that no verdict depends on, for example its development runbook and its eval guide.
- The analysis has no proof that no workflow of the marketplace asks for a test that fails before a bug fix. A grep of the skills found no such step.
