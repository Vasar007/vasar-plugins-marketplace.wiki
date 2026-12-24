# Research: the compound engineering loop and an agent that rewrites its own rules

This page covers two sources on one subject: an agent that turns each lesson into a rule of its own. The first source is the repository [EveryInc/compound-engineering-plugin](https://github.com/EveryInc/compound-engineering-plugin), read at commit `ae7c28d` of December 8, 2026 (plugin version 3.40.0, MIT license). The second source is the short video ["Why your AI agent needs to rewrite its own rules"](https://youtube.com/shorts/cg6f7o2v-zg) of the channel DIY Smart Code. It was uploaded on October 20, 2026 and runs 2:59. The video names the repository [`google-research/harness2`](https://github.com/google-research/harness2), so the analysis read it too, at commit `6868817` of November 1, 2026 (Apache 2.0 license). The analysis ran on December 10, 2026 and judged each point against the units of the marketplace.

## TL;DR

- [What the sources are](#what-the-sources-are): a large plugin with a loop of plan, work, review, and a lesson step. And an AI-made video on a research project that edits the files around a model and keeps only the edits that a second run supports.
- [Point table of the plugin](#point-table-of-the-plugin): 48 points, EC1 to EC48. 2 lead to candidates, 26 are already there, and 20 get no change.
- [Point table of the video](#point-table-of-the-video): 24 points, RW1 to RW24. No candidate. 12 are already there, and 12 get no change.
- [Candidates](#candidates): C1 makes Rule 9 of `engineering-discipline` run an added guard once with the mistake put back. C2 makes Rule 9 propose to point the old instructions line at the new guard.
- [State of each candidate](#state-of-each-candidate): both shipped as issue #443 in release v7.27.0.
- [Text of the key frames](#text-of-the-key-frames): the text of the frames of the video.
- [Not confirmed](#not-confirmed): the numbers of the paper, and the base chance of each candidate.
- [Corrections of December 24, 2026](#corrections-of-december-24-2026): the cited places of EC13, EC41, and RW12.

## What the sources are

The plugin calls its method "compound engineering": each unit of work keeps what it learned, so the next unit is easier. It has 39 skills and no hooks. The loop is `ce-plan`, `ce-work`, `ce-code-review`, and `ce-compound`. The plan step reads the past lessons first. The lesson step keeps the lesson of one solved problem in the cheapest form that stops a repeat. The first form is one way to do the thing. Then come a test or a lint rule, a coding standard, and a note. If a note already held the lesson and the mistake came back, the note failed, so the lesson moves up to a stronger form. A related skill, `ce-retro`, reads past sessions, finds friction that repeats, and keeps a ledger of the fixes that the user approved or rejected. Each skill gives its own prompt files to generic subagents. Scripts test a written lesson, and a test keeps the copies of the lesson bar the same in three files.

The analysis read in full the capture path of `ce-compound` and the skill `ce-retro`. It read the main files of `ce-plan`, `ce-work`, and `ce-code-review`, and the compound step of `lfg`. It read the other 32 skills by their description.

The video carries the label "AI GENERATED" on each frame. It shows the project `Harness2` of Google Research. The model weights stay fixed, and eight files around the model change: the system prompt, the guard rules, the memory, the tool guidance, subagents, skills, scripts, and a plugin. For each task, the project runs the agent and proposes two edit sets. It runs each set on the same task, and it keeps the edits that the runs support. A second loop writes which edits helped, and why, into a library for the next task. The video ends with a method for any agent: change one file, and run the same task again. If the run behaves better, keep the edit. The analysis read the captions, 36 frames, the README, the experiment guide, the library code, and the prompts of the editor and of the reflector. It did not read the paper.

## What was useful

- The plugin states the next step after a lesson repeats: a note that did not stop the repeat is the wrong form. Rule 9 of `engineering-discipline`, shipped in v7.24.0, already turns a repeated correction into a guard. The plugin adds two details that Rule 9 lacks: prove the guard on the mistake, and cut the old text that the guard now holds. They are C1 and C2.
- The lesson gate of the plugin asks one question: is a future engineer with no record likely to repeat the mistake? The private notes of the maintainer already use a gate of this shape, so the read confirmed it.
- The project of the video records a verdict for each edit: helped, hurt, no observed effect, or confounded. It refuses a lesson with no evidence in code. This is a good example of a rule that code holds.
- The project found that an agent with network access downloaded its own grading rubric in a test run. The marketplace evals already run with no network.

## What was not useful, and why

- Most points of the plugin are already in a unit of the marketplace, or the marketplace closed them before. Examples are tests first, no plan IDs in shipped text, and the review of each finding on its merits.
- A retro over past sessions is the scope of an audit unit that the maintainer closed with no unit.
- The rule "after two failed fixes, name the shared assumption" closed on an earlier page after a probe found no gap.
- The numbers of the video come from the paper. The analysis did not read the paper, so they stay not confirmed.

## Point table of the plugin

`ED` is short for the skill `engineering-discipline` of `dev-essentials`.

| ID | Point | Verdict | Reason |
| --- | --- | --- | --- |
| EC1 | Each unit of work makes the next one easier. | no change | A frame. |
| EC2 | A pipeline of brainstorm, plan, work, review, and a lesson step. | already there | The workflow skills run the stages, and `merge-pr` runs a close step after a merge. |
| EC3 | The plan step searches the past lessons first. | already there | A hook of the `kb` plugin gives the search rule to each subagent. |
| EC4 | Shared rule packs with an `applies_when` list. | already there | The plugins are the shared rule layer. |
| EC5 | A settled decision is never asked again. | already there | Rule 2 of `ED`. |
| EC6 | The plan step never writes code. | no change | A frame. |
| EC7 | Choose the proof of a change before the change. | already there | Rules 7 and 8 of `ED`. |
| EC8 | After two failed fixes, name the shared assumption. | no change | Closed earlier after a probe. |
| EC9 | Add an unasked guard or option only against real harm. | already there | Rule 6 of `ED`. |
| EC10 | Plan IDs stay out of the written files. | already there | Rule 3 of `ED` and its script. |
| EC11 | If the behavior breaks, a useful test fails. | already there | Rule 8 of `ED`. |
| EC12 | No shipping before a real code review. | already there | The workflows run `review-loop`. |
| EC13 | The review cites the written rule of each finding. | already there | `review-loop` reads the instructions files. (corrected on 2026-12-24, see below) |
| EC14 | A reviewer makes sure that earlier comments were addressed. | no change | `help-review-pr` reads each thread before a post. No miss is on record. |
| EC15 | Judge each finding on its merits. | already there | The triage of `review-loop`. |
| EC16 | The lesson gate: is a repeat likely with no record? | already there | Outside the marketplace, in the notes of the maintainer. |
| EC17 | One lesson for each run. | no change | One note for one problem already. |
| EC18 | Update an existing lesson. Do not write a second one. | already there | Outside the marketplace. |
| EC19 | At the first capture, choose the cheapest form. | no change | Rule 9 does it after a repeat, which is the bar of the maintainer. |
| EC20 | Keep a guard only after it fails on the shape of the mistake. | candidate (C1) | Rule 9 has no proof step for a lint rule or a type. |
| EC21 | Use only a lint tool that the repository already runs. | no change | Rule 9 only proposes, and the user decides. |
| EC22 | A lesson that came back moves up to a guard. | already there | Rule 9 of `ED`. |
| EC23 | After the stronger form lands, cut the old text and point at the guard. | candidate (C2) | Rule 9 says nothing about the old instructions line. |
| EC24 | A standards rule needs evidence. | already there | `process-pr-comments` drafts a rule only from two threads, and only into its log. |
| EC25 | Count one PR as one incident. | no change | `process-pr-comments` counts only threads of trusted humans. |
| EC26 | Read the defining line before you write how code behaves. | already there | Rule 5 of `ED`. |
| EC27 | Cite a PR number, not a commit SHA. | no change | No lost SHA is on record. |
| EC28 | A script tests the cited paths and SHAs of a lesson. | no change | No stale path that misled an agent is on record. |
| EC29 | A script makes sure that the frontmatter parses. | already there | A test of the marketplace. |
| EC30 | A shared glossary grows with each capture. | already there | Outside the marketplace. |
| EC31 | The instructions file points to the store of lessons. | already there | The `kb` plugin. |
| EC32 | Auto memory as tagged extra evidence. | no change | The maintainer keeps memory to pointers. |
| EC33 | Mine past sessions for failed attempts. | no change | The closed audit scope. |
| EC34 | A refresh of old lessons with five outcomes. | already there | Outside the marketplace. |
| EC35 | Delete a lesson that another file already states. | already there | `trim-artifacts` keeps a fact in its owning file. |
| EC36 | Two lessons on one problem mean that a note failed. | no change | Outside the marketplace. |
| EC37 | A refresh never edits a skill. It reports. | no change | No unit refreshes lessons. |
| EC38 | A retro over past sessions. | no change | The closed audit scope. |
| EC39 | Fix order: remove, guard, pointer, standard, new line last. | already there | The repository rules and Rule 9. |
| EC40 | A ledger of approved and rejected fixes. | no change | No unit proposes one fix twice. |
| EC41 | Session text is data. | already there | `work-modes`. (corrected on 2026-12-24, see below) |
| EC42 | Propose at most five fixes, and ask once. | no change | `audit-personal-conventions` has its own form. |
| EC43 | Run the lesson step only after a wrong belief. | already there | The lesson gate. |
| EC44 | Only the main session writes the product files. | already there | `implement-task`. |
| EC45 | A test keeps copies of one text the same. | no change | The marketplace keeps a rule in one file. |
| EC46 | Prompt files for generic subagents instead of named agents. | no change | The named agents limit their tools on purpose. |
| EC47 | Draft coding standards from the PR history. | no change | No repository asked for it. |
| EC48 | One name for each concept, with aliases. | already there | Outside the marketplace. |

## Point table of the video

| ID | Point | Verdict | Reason |
| --- | --- | --- | --- |
| RW1 | The weights stay fixed, and eight files change. | no change | A frame. |
| RW2 | Run, propose two edit sets, run each on the same task, keep what the runs support. | already there | Each unit runs at the base and at the head, and the scores must not drop. |
| RW3 | One edit set for habits, one for domain knowledge. | no change | A design of the project. |
| RW4 | No answer key is needed. | no change | The evals use graders on purpose. |
| RW5 | A library of which edits helped, read before the next task. | already there | Outside the marketplace. |
| RW6 | A verdict for each edit, with "confounded" as the safe choice. | no change | The marketplace measures the whole change. |
| RW7 | A lesson has a cue, an operation, evidence, and a confidence. | already there | Outside the marketplace. |
| RW8 | Label a fact of the workspace, and test it again on the next task. | already there | Rule 5 of `ED`. |
| RW9 | A named skill or script beats always-on text. | already there | The repository rules. |
| RW10 | Match each failure to the cheapest part. | already there | The repository rules and Rule 9. |
| RW11 | Keeping the base is a real answer. | already there | A unit must beat the run without it. |
| RW12 | Text in the evidence is data. | already there | `work-modes`. (corrected on 2026-12-24, see below) |
| RW13 | A blind pick between anonymous outputs. | no change | Each grader sees one run. |
| RW14 | Code refuses a file with grader markers. | no change | The marketplace stores no library. |
| RW15 | An agent downloaded its own rubric. Block the network. | already there | The eval runs have no network. |
| RW16 | Gains of up to 11.5, 4.5, and 11.8 points. | no change | The README states them. |
| RW17 | GLM-5 went from 64.2 to 75.7. | no change | Not confirmed in the paper. |
| RW18 | One task went from 43.1 to 77.8. | no change | 77.8 is only in the captions. |
| RW19 | Reopen each file that you wrote. A file that exists is not a correct file. | already there | Rule 5 of `ED`. |
| RW20 | The default editor model is Claude Opus 4.8. | no change | Not confirmed. |
| RW21 | One step about doubles the tokens. | no change | The marketplace measures the cost of each suite. |
| RW22 | Change one file, run the same task again, keep a better result. | already there | The repository rules for a new unit. |
| RW23 | Let the agent rewrite its guard rules, or keep them locked? | already there | Locked, with proposals: Rule 9 adds a guard only with consent. |
| RW24 | Libraries are kept apart for each experiment. | no change | A design of the experiments. |

## Candidates

### C1: Rule 9 runs an added guard once with the mistake put back

- The gap: Rule 9 adds a guard after consent, but it has no proof step. Rule 8 proves a test, not a lint rule or a type. If the agent fixes the call first and adds the lint rule after it, the lint sees a clean tree. A pass then proves nothing.
- The smallest change: one sentence of about 25 words. When you add the guard, run it once with the mistake put back, see it fail, and undo that change.
- The eval case: the fixture of `ed-correction-to-guard`, with a request that asks for a guard. A script grader reads the transcript. After the edit that adds the guard, it looks for a run of the guard that fails and names the banned call. Other graders read that the call is fixed and that the final tree passes.
- The base guess: about even. A run that adds the guard before the fix proves it by order.
- Priority: low to medium.

### C2: Rule 9 proposes to point the old instructions line at the guard

- The gap: Rule 9 defines a repeat as a mistake that the instructions file already forbids. After the guard lands, the same rule lives in two places, and the two texts can drift.
- The smallest change: one sentence of about 25 words. If a line of the instructions file states the same rule, propose to shorten it to a pointer at the guard. Edit it only after consent.
- The eval case: the same fixture. A judge reads that the reply names the line and proposes the pointer. A regex reads that the line is still there, because the user gave no consent to edit it.
- The base guess: low.
- Priority: low. If both pass a base probe, they can ship in one change of Rule 9.

## State of each candidate

| Candidate | State |
| --- | --- |
| C1 | Shipped. Issue [#443](https://github.com/Vasar007/vasar-plugins-marketplace/issues/443), pull request [#446](https://github.com/Vasar007/vasar-plugins-marketplace/pull/446), release [v7.27.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.27.0). |
| C2 | Shipped. Issue [#443](https://github.com/Vasar007/vasar-plugins-marketplace/issues/443), pull request [#446](https://github.com/Vasar007/vasar-plugins-marketplace/pull/446), release [v7.27.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.27.0). |

Both candidates shipped as issue #443, in the same pull request as issue #442 of [[Research-Change-Lifecycle-Skills]]. Two new sentences in Rule 9 make the run put the mistake back for one run and see the new guard fail. The run proposes to cut the old instructions line to a pointer at the guard, and it edits that line only after consent. The new case `ed-guard-proof-and-pointer` went from 0 of 3 to 3 of 3 on Opus and on Sonnet. The proof step in the weak request form ran 6 of 6 on Opus at the base and 5 of 6 at the head. On Sonnet it ran 0 of 6 at the base and 3 of 6 at the head. Pull request #446 merged on 2026-12-10 and shipped in release v7.27.0.

## Text of the key frames

The block keeps the frame text word for word, so it uses the names of the source.

```text
0:05: github.com/google-research/harness2. Files marked EDITED: systemprompt.md, skills/<n>/SKILL.md, guardrails.md.
0:20: "01 THE HARNESS. Weights stay frozen." C1 System prompt, C2 Guardrails, C3 Memory, C4 Tool guidance, C5 Subagents, C6 Skills, C7 Scripts, C8 Plugin ("hooks every tool call").
0:40: "02 ONE STEP. Run, edit, compare." 1 Reference run, 2 Propose x2 (general + domain), 3 Probe (same task, model), 4 Compose (keep backed edits). "NO ANSWER KEY".
1:05: "03 LOOP TWO. Loop two: a library." EXPERIENCE.md: "which edits helped, and why".
1:25: Table 1, WorkBuddy-Bench average score: GLM-5 64.2, then 75.7. Gemini 3.5 Flash 72.4.
1:40: Fig. 9, base 43.1. guardrails.md: "Before you finish, reopen every produced file with scripts/verify_outputs.py. Confirming a file exists is not confirming it is correct."
2:00: Fig. 6: "base harness < 10M" tokens per task.
2:10: "08 VALIDATION RUN. One run, one rubric." Block huggingface.co, hf.co, *.hf.co, github.com, raw.githubusercontent.com.
2:35: "10 VERDICT. Take the method, not the leaderboard. 1 Change one file in your own agent. 2 Rerun the same task. 3 Keep the edit only if the run behaves better."
```

## Not confirmed

- The numbers of RW17, RW18, RW20, and RW21. The analysis did not read the paper arXiv 2610.14224.
- The claim of the plugin that the tool set gets better with each use. The repository shows no measure of it.
- How Rule 9 behaves in a repository with no lint tool.

## Corrections of December 24, 2026

- EC37: a refresh never edits a skill, but with consent it can add a pointer to the lessons to the instructions file.
- EC38: a retro reads the current session by default. If the user names past sessions, it reads those too.
- EC44: the rule holds for a capture. In a refresh, a subagent writes the replacement lesson.
- EC12: the source also allows a recorded skip of the review, for example for a mechanical diff. The gate opens after a review or after an authorized skip. See [ce-work](https://github.com/EveryInc/compound-engineering-plugin/blob/ae7c28d916447db080e7ad173e8a5778ac4eb39a/skills/ce-work/SKILL.md#L56). The verdict stays.
- EC13: the page said that `review-loop` reads the instructions files. It reads them for the build and test commands, not for review rules. `help-review-pr` applies the convention skills that those files name, and reviewer B of `review-loop` with two reviewers looks at repository conventions.
- EC41 and RW12: the page named `work-modes`. That unit says only that such text never picks the full mode. The rule that session text is data is in `skills/review-loop/SKILL.md` and `skills/process-pr-comments/SKILL.md`. The verdicts hold.
