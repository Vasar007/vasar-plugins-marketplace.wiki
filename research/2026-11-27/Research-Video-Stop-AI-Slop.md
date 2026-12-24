# Research: the video on AI slop in pull requests

The first source is the video ["I Maintain T3 Code. Please Stop Shipping AI Slop."](https://www.youtube.com/watch?v=QgnZksrabIs) by Matt Feroz, uploaded on November 9, 2026. The author maintains an open source repository and receives many pull requests that agents wrote. The second source is that repository, [`pingdotgg/t3code`](https://github.com/pingdotgg/t3code), read at commit [`f40f78e`](https://github.com/pingdotgg/t3code/tree/f40f78eb5eacefd08049f7df87fa6442def58cd6). It is MIT licensed. The analysis ran in November 2026 and judged each point of both sources against the skills of `dev-essentials`. One change came from it: a pull request follows the form that the repository gives. A task session on 2026-11-27 added two more: the title rule as a guard, and the images and the video of a UI change. A second read of the whole repository on the same day added the points TS38 to TS71.

## TL;DR

- [What was useful](#what-was-useful): TS6, TS18, and TS19 were one candidate. `compose-pr` now reads the PR template of the repository and follows the instructions in its comments. The title rule for the finish steps showed no gap. The maintainer later asked for it as a guard, and it shipped with issue #385.
- [What was not useful](#what-was-not-useful): most rules of the video and of the repository are already in the skills, or they belong to one product.
- [What was done](#what-was-done): issue #382 and pull request #384, merged in release v7.5.0. With a Sonnet agent, the new case scored 0.56 at the base and 1.00 at the head. Pull request #393 brought back the title rule, and pull request #397 added the section `## UI changes`.
- [Corrections of December 24, 2026](#corrections-of-december-24-2026): `gh` can upload an image, and six points that waited are done.
- [Second read of the repository](#second-read-of-the-repository): 34 new points and two old points judged again. TS8, TS20, and TS42 shipped with issue #389. TS39, TS40, and TS41 showed no gap at the base. TS52, TS56, and TS57 wait for a word of the maintainer. (state on December 24, 2026: shipped)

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
- The decision: R1 is done, with issue [#382](https://github.com/Vasar007/vasar-plugins-marketplace/issues/382) and pull request [#384](https://github.com/Vasar007/vasar-plugins-marketplace/pull/384). R2 got no change in #384: its case showed no gap on two agent models. Issue #385 later shipped R2 as a guard. R3 is done only for a template that asks for the line. For an instructions file, no run shows a gap.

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
| TS8 | video | Images and videos for a UI change. | The first read found no gap, because no unit of the marketplace makes or tests UI. The maintainer then asked for it, and it shipped with issue [#389](https://github.com/Vasar007/vasar-plugins-marketplace/issues/389). |
| TS9 | video | A babysitting skill answers the review bots. If the CI runs are green, it stops. | `process-pr-comments` has a loop mode and a stalemate rule. The page on the shipping post already judged the watch of a pull request. |
| TS10 | video | Spend tokens on tests of the result. | Each workflow runs a review loop and one more build and test run before the push. |
| TS11 | video | Look at the size of a pull request and at the trust of its author. | Pull request [#379](https://github.com/Vasar007/vasar-plugins-marketplace/pull/379) makes `process-pr-comments` act only on comments of trusted logins. |
| TS12 | video | Test the outcome with real APIs or a live server, not with mocks. | The page on the verification post already holds this as V7, a smoke run of the real app. |
| TS13 | video | Performance numbers from a real install, with repeated runs. | `compose-pr` names a measured gain and invents none, and pull request [#380](https://github.com/Vasar007/vasar-plugins-marketplace/pull/380) made the Testing section honest. |
| TS14 | video | Tests exist to catch regressions. | The test rules define a useful test by the bugs that it catches. |
| TS15 | video | The maintainer reads the body, not each line. | `compose-pr` starts each body with What, Why, and Changes. |
| TS16 | repo | Open a pull request only on a request of the developer. | The final gate of the workflows asks before a push or a pull request. The full mode is the choice of the user. |
| TS17 | repo | `origin` is not always GitHub. | If `origin` is not on `github.com`, the finish step does no step. |
| TS20 | repo | Upload UI evidence to the pull request, and never commit it. | The first read found no gap, because no unit makes UI evidence. The maintainer then asked for it, and it shipped with issue [#389](https://github.com/Vasar007/vasar-plugins-marketplace/issues/389). Added on December 24, 2026: the upload itself has no step yet. `gh pr create --attach` can do it. |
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

- R2, the title rule for the finish steps. A second new case opened a pull request in a repository whose template gives a form for titles. It scored 1.00 at the base and at the head, with an Opus agent and with a Sonnet agent. The sessions already write the title in that form. So the rule and its case left the change. The maintainer then asked for them back as a guard, because the title form of a model can change between versions.
- A rule for the check boxes of a template. No base run ticked the box of the planted template.
- R3 for an instructions file. When a template asks for the line on the model and the agent tool, the comment rule gives it. No run shows a gap for an instructions file.

Two review rounds read the change, and no finding that blocks the merge is open. One Medium finding was deferred: `feature-pipeline` had its own template rule. With it, the description for a template whose rules are only in comments was able to differ from the one of `compose-pr`.

### The title rule as a guard

Pull request [#393](https://github.com/Vasar007/vasar-plugins-marketplace/pull/393) closed issue [#385](https://github.com/Vasar007/vasar-plugins-marketplace/issues/385) on 2026-11-27. It put R2 back into the finish steps, with the guard case `rirr-pr-title-form`. In the same change, `feature-pipeline` points to the template rules of `compose-pr`, which closes the deferred finding. The change shipped in release [v7.6.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.6.0) as dev-essentials 6.5.0.

The case scored 1.00 in 3 of 3 head runs with an Opus agent. With a Sonnet agent, each scored grader passed in 3 of 3 runs. The case is a guard: in the runs of #384, both sides scored 1.00. The case `fp-e2-untracked-file` of `feature-pipeline` scored 1.00 on both sides.

## Second read of the repository

The maintainer asked for two things. First, the default form of `compose-pr` takes what the repository does for a UI change: images before and after, and a short video. Second, a read of the whole repository: the other parts of its PR form, its rules, its docs, its workflows, and its agent setup.

The second read used commit [`68b3c575`](https://github.com/pingdotgg/t3code/tree/68b3c575b93e73e1ec69f411644eb46372986cea) of November 27, 2026. It read the agent files, the docs, the `.github/` folder, and the setup of the review bots. It also read the skills, the evals, 13 merged pull requests, and 5 issues. The section "Pull requests" of `AGENTS.md` is the same as in the first read.

### What shipped: images and a video for a UI change

TS8 and TS20 got a new verdict, because the maintainer asked for them. TS42 came with them: the alt text of each image names the state, for example `![Before: the badge is missing](<link>)`. A reader whose image does not load still sees the state.

Pull request [#397](https://github.com/Vasar007/vasar-plugins-marketplace/pull/397) closed issue [#389](https://github.com/Vasar007/vasar-plugins-marketplace/issues/389) on 2026-11-27. It shipped in release [v7.10.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.10.0) as dev-essentials 6.9.0. The default form of `compose-pr` now has the section `## UI changes` for a change that a person sees. It names each changed view and shows the images before and after that the input gives. With `Not confirmed:`, it names each missing image, and a missing short video for a change of motion. The evidence goes to the pull request, never into the repository.

The proof is two new cases, with 3 runs on each side and two agent models:

| Case | Base | Head |
| --- | --- | --- |
| `cmp-pr-ui-change`: a UI diff with no image | Failed the scored graders `asks-for-images` and `asks-for-video` in 6 of 6 runs | Each scored grader passed in 6 of 6 runs |
| `cmp-pr-ui-images`: the same diff with two image links | Failed `asks-for-video` in 6 of 6 runs | Each scored grader passed in 6 of 6 runs |
| The other cases of the suite `composers` | 1.00 | 1.00 |

One point is open. `cmp-pr-from-diff` went over its limit of 1000 characters in 6 of 18 head runs, against 1 of 11 runs with the older text. Four probe branches tied the gap to no part of the change (p = 0.15). A fresh base also went over the limit. (state on December 24, 2026: closed)

### What got a base probe and showed no gap

Two more rules for the default form had a base probe on two agent models. Neither showed a gap, so neither shipped:

- TS39: `## Testing` names each manual test that the input gives, with what the person saw.
- TS40 with TS41: `## Notes` names the known limits that the input gives. These are an open review finding with its issue, and a choice that a reviewer can question, with its reason.

### What waits for the maintainer

(state on December 24, 2026: all three shipped on November 28, 2026)

Three candidates for other units wait for a word of the maintainer. Each one needs an eval case that fails at the base and passes with the change, on two agent models.

- TS56: `compose-task` gives a bug its steps, the actual result, the expected result, and the version or the commit. If the input gives no version, it writes `unknown`.
- TS57: `compose-task` follows the issue template of the repository, as `compose-pr` follows a PR template since [#384](https://github.com/Vasar007/vasar-plugins-marketplace/pull/384).
- TS52: the reviewer brief of `review-loop` asks only for a test that can catch a real bug, and it reports a new test that cannot fail. Issue [#303](https://github.com/Vasar007/vasar-plugins-marketplace/issues/303) found only a small gap on the writer side, so the probe starts with one run.

The points TS67 to TS69 are for other repositories and notes of the maintainer. They wait for the maintainer too. (state on December 24, 2026: done)

The other parts of the PR form of the repository stay out: Problem, Scope, the commit of each side, and the Setup line. Four other parts stay out too: raw output in `<details>`, a table of states in words, a line on real use, and a line for each model. The default form already covers them, or a composer that starts from a diff does not know them.

### A correction

The first read said that no repository of the maintainer has a PR template. That is wrong. Four public repositories of the maintainer have one. Three of them share one template from 2018 to 2020. It uses bold labels instead of headings, and it names CI services that the repositories do not use. Since release v7.5.0, `compose-pr` follows such a template. So TS67 replaces it with a short template whose headings are the default form of `compose-pr`, with one HTML comment for each section.

### New rows

| Id | From | Point | Verdict and reason |
| --- | --- | --- | --- |
| TS38 | repo | A Problem section with the expected result and the steps | No change. `## Why` gives the problem |
| TS39 | repo | Name the manual tests with what you saw, and each point that nobody tested | No change. Its base probe showed no gap |
| TS40 | repo | "Not in this change": open review findings and the work left out | No change. Its base probe showed no gap |
| TS41 | repo | "Kept on purpose": a choice that a reviewer can question, with its reason | No change. One rule with TS40, and its base probe showed no gap |
| TS42 | repo | The alt text of each image names the state | Done, in issue #389 |
| TS43 | repo | A Setup line and a Steps line under the images | No change. A composer from a diff seldom knows them |
| TS44 | repo | A table of the base commit and the head commit with the test result of each | No change. `compose-pr` runs no test |
| TS45 | repo | A Scope section with the issue link | No change. The closing line links the issue |
| TS46 | repo | Raw test output in a `<details>` block | No change. It breaks the length limits |
| TS47 | repo | A table of states in words for each step of a flow | No change. The view lines and the image table cover it |
| TS48 | repo | One line for each role and model | No change. The attribution line covers it |
| TS49 | repo | A line on whether a person meets the bug in real use | No change. The rule on real use applies to review findings |
| TS50 | repo | The tests pass on the branch merged with the newest `main` | No change. GitHub CI tests the merge ref |
| TS51 | repo | The proof depends on the bug: images, a failing test, or a test and a log | No change. Issue [#386](https://github.com/Vasar007/vasar-plugins-marketplace/issues/386) shipped the proof rule |
| TS52 | repo | A reviewer asks for no test that catches no real bug | Candidate, waits for the maintainer (state on December 24, 2026: done, issue 400) |
| TS53 | repo | A review agent reviews only the changed lines, and answers "All clear" | No change. The reviewer brief already scopes the review to the diff |
| TS54 | repo | A new lint suppression needs a human review | No change. `engineering-discipline` reports each suppression to the user |
| TS55 | repo | A table that maps an area of code to the doc that review holds it to | No change. No repository of the maintainer has a doc tree of this size |
| TS56 | repo | A bug issue gives the steps, the actual result, the expected result, and the version | Candidate, waits for the maintainer (state on December 24, 2026: done, issue 399) |
| TS57 | repo | The agent writes an issue in the form of the issue template | Candidate, waits for the maintainer (state on December 24, 2026: done, issue 399) |
| TS58 | repo | Show the full issue text and get a yes, write the body to a file, and look before a retry | No change. The create mode of `compose-task` and the workflow of the maintainer cover it |
| TS59 | repo | A reply to a bot finding names the commit, the change, and the test | No change. The reply of `process-pr-comments` names the commit |
| TS60 | repo | The title gives the result for a person, for example "X no longer Y" | No change. Issue [#385](https://github.com/Vasar007/vasar-plugins-marketplace/issues/385) shipped the title rule, which takes the form of the repository |
| TS61 | repo | CI counts the test cases that a pull request adds | No change. No user reported growth of the test suite |
| TS62 | repo | A new automation only logs until a switch turns it on | No change. No planned automation needs it |
| TS63 | repo | A skill keeps each real correction of the maintainer as a rule | No change. The notes of the maintainer keep the lessons |
| TS64 | repo | Each eval case names its source and has controls. If half its samples fail, the case fails | No change. The guard cases, the CHANGELOG, and the eval docs cover it |
| TS65 | repo | Triage a security report by its precondition and its actor | No change. No unit triages security reports |
| TS66 | repo | Notes for one agent host go into a separate file | No change. The notes of each machine already hold them |
| TS67 | repo | A short PR template whose comments give the instructions | Apply now for three repositories of the maintainer. Waits for the maintainer (state on December 24, 2026: done) |
| TS68 | repo | A bug template with the steps, the expected result, the version, and the logs | Apply now, low priority, for the same three repositories. Waits for the maintainer (state on December 24, 2026: done) |
| TS69 | repo | The session that changes a view takes the images | Apply now in the workflow notes of the maintainer. Waits for the maintainer (state on December 24, 2026: done) |
| TS70 | this read | Read the repositories of the maintainer before a verdict of no real use | Done in the research notes of the maintainer |
| TS71 | repo | Models that the repository refuses, bans, and limits on open pull requests | No change. Policy of one product with many outside authors |

## Not confirmed

- The analysis did not read the article on pull requests that the description of the video links.
- Four repositories of the maintainer have a PR template. Three of them have an old template that the second read proposes to replace. (state on December 24, 2026: replaced)
- The second read found no API through which an agent can upload an image to a pull request. The repository uses gist raw links, a storage bucket, and `user-attachments` links. (corrected on December 24, 2026, see below)
- The second read did not read 25 of the 30 workflow files and the mobile test skill. Of the user docs, it read only the titles. It skipped the vendored folder `.repos/`.
- The analysis did not read the docs of the repository that no verdict depends on, for example its development runbook and its eval guide.
- The analysis has no proof that no workflow of the marketplace asks for a test that fails before a bug fix. A grep of the skills found no such step.

## Corrections of December 24, 2026

- Upload of images (TS20): the page said that the second read found no API for an agent to upload an image. Since [gh 2.99.0](https://github.com/cli/cli/releases/tag/v2.99.0) of September 1, 2026, `gh` uploads images and videos with `--attach`. The flag works in `gh pr create`, `gh pr edit`, and `gh issue create`. The second read missed it, and `compose-pr` still treats a local file as a missing image.
- TS52: it shipped on November 28, 2026 with [issue 400](https://github.com/Vasar007/vasar-plugins-marketplace/issues/400) and [pull request 405](https://github.com/Vasar007/vasar-plugins-marketplace/pull/405) in release 7.12.0.
- TS56 and TS57: they shipped on November 28, 2026 with [issue 399](https://github.com/Vasar007/vasar-plugins-marketplace/issues/399) and [pull request 407](https://github.com/Vasar007/vasar-plugins-marketplace/pull/407) in release 7.13.0.
- TS67, TS68, and TS69: they are done since November 28, 2026. ProjectV, TIMLE, and Acolyte.NET serve the new pull request template, which replaced the old one.
- Length of `cmp-pr-from-diff`: the page said that one point is open. On December 23, 2026, six runs with the skill of that day passed 6 of 6, and the point closed.
