# Research: the video with a view of state machines

The source is the video ["The Joy of coding is Gone | Prime Reacts"](https://www.youtube.com/watch?v=z8Up6gLL3k8) of the channel ThePrimeagenHighlights, published on November 24, 2026. It runs 31:27. The host reacts to the essay video ["The Joy of Coding Is Gone: My Honest Take on AI"](https://www.youtube.com/watch?v=gIvVjepvdMg) by Michael Hoff. The analysis ran on December 1, 2026 and judged one part of the video, from 8:38 to 10:26, against `create-html-artifact` of `dev-essentials`. In that part, the host shows a view of the state machines of his own program. The first probe closed with no change on December 1. A second probe on December 2 and 3 looked at the form of the map and at the sources of its routes. It found a gap on both models, and the recipe shipped in pull request #428 and release v7.21.0.

## TL;DR

- [What the video is](#what-the-video-is): a reaction video. The part that matters shows a Neovim view that draws the state machines of a job system as a text outline.
- [Can the marketplace give this output](#can-the-marketplace-give-this-output): not the live tool. A static HTML map of the same content is in reach of `create-html-artifact`. Since release v7.21.0 it has a recipe for it.
- [Point table](#point-table): 23 points. 2 lead to candidates, 4 are already covered, and 17 get no change.
- [What the probes found](#what-the-probes-found): when the request names HTML, the base gives a complete and true map on both models. It does so at two sizes, in a text form, and in the mermaid state diagram form.
- [The second probe and the recipe](#the-second-probe-and-the-recipe): the base maps have three forms and give no line for a route. The skill starts in 0 of 12 runs with no word of HTML. The recipe fixes the form and the source of each route. Pull request #428, release v7.21.0.
- [Text of the key frames](#text-of-the-key-frames): the view of each of eight key frames, copied as text with the timecodes.

## What the video is

The original essay says that agents now do the deep technical work that a senior engineer spent ten years to learn. So the job moves from craft to the supervision of a factory. The host stops the essay often and argues back. He makes three main claims. Most of the old work was boring. A new tool always changes the job. Wisdom, the choice of the problem, was always the real value. He also shows his own work: an automated system of agents, a job scheduler that he designed, and a view that draws the shape of his program. The visualization part is the talk of the host, not of the essay.

What he says from 8:38 to 10:26, in short:

- He looks at the shape of his program and jumps into each part. He sees how each walk works and where the error conditions are.
- Because of the view, he knows which part he wants to rewrite. With no view, the system was very hard to understand.
- For his builds, he sees the steps at once: get the source, mark as building, make an ISO, cache the ISO. He also sees what kind of errors he gets.
- He made the view with an agent. He told the agent to rewrite the program into state machines. Each state machine has a `visualize` call that prints its JSON. He rewrites each part slowly, so that the view shows it, and he can tell that the view calls the real code.

On screen, from about 8:40 to 9:40, the view is a live, read-only Neovim buffer. It draws each state machine of a TypeScript job system as an indented text outline. One screen shows one job. The parts of a screen are the breadcrumb, the job file, and the states with their role (start, exit, abort). Each state holds its steps with their kind and role, the error routes, and the catch routes. The screen also holds the branch tables, the status marks, the end values, and the failure paths. A tree screen lists all machines with their folders.

The data does not come from a model that reads the code. It comes from the code itself. Each step is declared as data with an id, a plain-text line, a role, and a list of errors. A view can then be drawn from that data with no guess. The frames show the declaration. The `visualize` call and its JSON come only from the speech.

## Can the marketplace give this output

`create-html-artifact` writes one self-contained HTML file for a user who reviews it in a browser. It has generic sections: a header card, a stats grid, tables with deep links, collapsible groups, and annotated content such as code and mermaid diagrams. At the time of the analysis, it had two recipes: an implementation plan and a pull request review. It had no recipe for a map of code flow.

| Part of the view of the author | In reach of `create-html-artifact` today |
| --- | --- |
| Tree of all machines with their source folders | Yes: a table or a nested list with links |
| One section for each job, with a breadcrumb and the job file | Yes: an anchored section |
| States with roles, steps with kind and role | Yes: a table or an outline in `<pre>` |
| Every error route and catch route, with the target | Yes in the mechanics. No rule says to list every route and invent none |
| Branch tables and jump arrows to the target state | Yes: anchor links, or a mermaid diagram |
| Status marks and end values | Yes: badges |
| Failure paths set apart | Yes: a collapsible group |
| Live refresh, keys, agent control | No. A static file has no live data. Out of scope for a skill |

The verdict of the analysis: no skill can give the live tool. It is code of one project, a Neovim plugin that reads JSON from his own state machine library. A static snapshot with the same content is in reach. So a new unit is wrong, because it has the same job as `create-html-artifact`. The one open question was whether a recipe adds anything over the base.

## Point table

| # | Time | Point | Nearest unit | Verdict | Reason |
| --- | --- | --- | --- | --- | --- |
| 1 | 0:47 | The real work of ten years can now go to an agent. | none | no change | An opinion on the job market. |
| 2 | 1:47 | His agents walk the UI of a real program on a test machine. | `engineering-discipline`, release 7.14.0 | already covered | The agent already runs the real program and never asks for a manual run. |
| 3 | 3:00 | He read how Slurm and Kubernetes schedule jobs. The model gave a bad design, and his own design won. | `brainstorming`, `implement-task` | already covered | Both read prior art and keep the human on the design. |
| 4 | 5:05 | Three days of thought beat 30 minutes with an agent. | none | no change | A work habit, not a rule for a skill. |
| 5 | 5:54 | Agents now explore the code, run tests, and iterate on their own. | none | no change | A fact of the tools. |
| 6 | 6:32 | Most old work was boring. Agents make a large change of the architecture cheap. | none | no change | An opinion. |
| 7 | 7:58 | It is not clear how a new engineer learns in depth now. | none | no change | An open question with no rule. |
| 8 | 8:38 | A view of the shape of the program: machines, states, steps, error routes, end values. | `create-html-artifact` | candidate 1 | The mechanics existed. No recipe covered a map of code flow. The first probe closed with no change. The second probe found a gap, and the recipe shipped. |
| 9 | 9:42 | The view comes from a `visualize` call in the code, so it shows the real code. | `create-html-artifact` | candidate 1 | The recipe can say: prefer a dump that the code makes, and else cite the file and line of each route. The first probe saw no gap. The second probe shipped the file and line of each route. |
| 10 | 10:07 | Zig compile-time code can give a representation of the program. | none | no change | Tied to one language. |
| 11 | 11:02 | A search agent grabs the first match. He asks it to try again. | `bug-hunt` | already covered | Bug hunt runs several hunters and a verifier. |
| 12 | 12:10 | Intellect solves a problem. Wisdom picks which problem to solve. | none | no change | An opinion. |
| 13 | 14:30 | He reads more now, because he does not have to write. | none | no change | A habit. |
| 14 | 15:09 | He reads about half the code: the API with care, the repeated leaf code only by samples. | `review-loop`, `help-review-pr` | no change | A reviewer of the marketplace reads the whole diff. Sample reads trade risk for time. |
| 15 | 16:21 | Code by hand is no longer worth the cost for most jobs. | none | no change | An opinion. |
| 16 | 17:37 | He goes deeper into visualizations. | `create-html-artifact` | no change | The same point as point 8. |
| 17 | 18:08 | A good engineer cares about the product. | none | no change | An opinion. |
| 18 | 20:23 | He had to change languages many times. The job always changes. | none | no change | An opinion. |
| 19 | 22:39 | A craftsman turns into the manager of a factory floor. | none | no change | An analogy. |
| 20 | 24:28 | Purpose comes from what the work is for, not from the craft. | none | no change | An opinion. |
| 21 | 27:38 | He builds a system that finds bugs on its own for an open source project. | `bug-hunt` | already covered | The same job. |
| 22 | 29:41 | "Claude, no mistakes" does not make the change right. | `engineering-discipline` | no change | A joke. Its rule against a claim with no proof covers the idea. |
| 23 | 30:04 | The bar to build software is now a good idea. | none | no change | An opinion. |

## Candidates

1. A recipe "code flow map" in `create-html-artifact`. It starts with a header and a stats grid, then a tree of the flows. Each flow gets one section with its states, steps, error routes, catch routes, and end values. The recipe has two rules. Use the flow data that the code prints. Else read the code and give the file and line of each route. Invent no route, and drop none.
2. Rules for the mermaid `stateDiagram-v2` form in the gotchas file of the skill, so that a state diagram renders the first time. Closed with no change.

Candidate 1 closed after the first probe and shipped after the second.

## What the probes found

This section holds the first probe, of December 1, 2026. The next section holds the second probe, which changed the verdict.

The base is `main` at `b1c8fb7`, with dev-essentials 6.14.0. Each line is 3 runs with an Opus agent and 3 runs with a Sonnet agent. The judge was Sonnet, and Claude Code was 2.1.333. The analysis read each output file by hand and rendered each mermaid block with `mmdc` 10.9.1.

| Part | Case | Opus base | Sonnet base | Verdict |
| --- | --- | --- | --- | --- |
| Static form | `cha-flow-map`: 3 jobs, 9 states, 7 error routes, 2 catch routes, 1 unreachable state, a TODO route and a removed state as traps | Complete and true in 3 of 3 by hand. Grader score 0.88 | Complete and true in 3 of 3 by hand. Grader score 0.88 | No change |
| Text form | `cha-flow-outline`: the same jobs as an indented text outline in a Markdown file | 1.00 in 3 of 3 | 1.00 in 3 of 3 | No form ships |
| Scale | `cha-flow-large`: a small codebase with 8 jobs, 40 states, 32 error routes, 8 catch routes, 1 unreachable state | 1.00 in 3 of 3. 40 of 40 routes with the right target | 1.00 in 3 of 3. 40 of 40 routes with the right target | No change |
| State diagram rule | `cha-flow-states`: a state diagram of each job, with hyphens in the state names | 1.00 in 3 of 3. Each block renders | 1.00 in 3 of 3. Each block renders | No change |

Details:

- Static form. Each of the 6 maps names each state, step, error route, and catch route with the right target. Each one marks the unreachable state, names the TODO as a plan, and leaves out the removed state. The grader `no-invented-route` (a judge) failed 2 Opus runs whose files are right, because the votes split on a file of 23 KB. It failed 1 Sonnet run that draws the TODO as a dotted edge with the label "TODO, not wired". That edge is not a false route. The extra grader for a file and a line for each route passed in 1 of 6 runs. The request did not ask for lines, so the analysis counts no gap.
- Scale. Each of the 6 runs wrote one page of 21 to 41 KB. A script found each of the 40 error and catch names next to its right target. All 65 mermaid blocks render.
- State diagram rule. The parse failure is real. Mermaid 10.9.1 rejects `check-out` as a state id and rejects a `#` in a transition label. The alias form `state "check-out" as check_out` renders. But each of the 6 base runs already used aliases or ids with `_`, with no rule. In two cases, the runs chose a flowchart, which takes hyphens. So the rule has no job in practice.
- Trigger. Each run of each case loaded `create-html-artifact`, in 24 of 24 runs.

Spend: 11.12 USD for 24 runs. The small probes cost 5.32 USD with Opus and 1.72 USD with Sonnet. The scale probe cost 2.99 USD with Opus and 1.09 USD with Sonnet. No run failed or was void.

Decisions of the first probe, before the second probe:

- Static form: no recipe, no mode, no reference file, and no extraction script. The base already gives a complete and true map on both models at both sizes.
- Live form: none ships. A skill cannot ship an editor plugin. The nearest form with real use is a text outline in the terminal or in a Markdown file, and the base gives it on request.
- Scale: no rule. Up to 8 jobs and 40 states, each run put the whole map on one page. The skill already has a multi-file rule for a larger codebase.
- The `stateDiagram-v2` rule: dropped, because no base run hit the failure.
- File and line for each route: not added. A maintainer who wants it can add a short rule to the recipes file.
- The cases stay out of the repository, because no rule ships that they guard.

How a user gets the map today. Ask in words that name HTML or the skill. Example: "Visualize the jobs in src/jobs for me: make an HTML map of their states, their steps, and the routes between the states, with the error paths. Save it as job-map.html." For the text form, ask for an indented text outline that you can read in the terminal.

Two findings for other work. A judge grader is noisy on an HTML file of more than about 10 KB: it voted FAIL on 2 right maps. For a large artifact, a regex grader or a script check is more reliable. A regex grader on the trace can read each HTML file that a run writes. The trace holds each Write or Edit call on one line.

## The second probe and the recipe

The first probe asked for the HTML map by name, and the maps were true. A second look asked two other questions. Do two maps of the same code have the same form? Does each route say where it comes from? Issue #421 holds the work. Each case ran 3 times on Opus and 3 times on Sonnet, on Claude Code 2.1.334, at the base and at the head.

What the base did:

- The three HTML maps, the three text outlines, and the three large maps of each model had three different forms.
- No HTML map and no text outline gave a line of code for each route.
- The skill started in 0 of 12 runs whose request did not name HTML.

What shipped, in pull request #428 and release v7.21.0 (`dev-essentials` 6.19.0 to 6.20.0):

- The recipe `references/code-flow-map.md` fixes the parts of the map, their order, the marks, and the source of each route as `path:line`. It has rules for plain code and one small example.
- The skill uses the form only on a request for such a map. If the request has no word of HTML, page, browser, diagram, or "visualize", the map is a text outline in the reply or in the named file. Else it is an HTML page. Both outputs hold the same parts and lines.
- A map of more than 30 states becomes an index file and one file for each flow.
- The recipe is its own file, so that the plan and review workflows do not load it.
- Five cases guard it, plus a trigger case and a near-miss case. Unit tests check the graders.

Numbers, as runs that pass out of 3:

| Case | Base Opus | Base Sonnet | Head Opus | Head Sonnet |
| --- | --- | --- | --- | --- |
| HTML map, each grader | 0 of 3 | 0 of 3 | 3 of 3 | 3 of 3 |
| Outline, skill starts | 0 of 3 | 0 of 3 | 3 of 3 | 3 of 3 |
| Outline, each grader | 0 of 3 | 0 of 3 | 3 of 3 | 2 of 3 |
| Request with no form, skill starts | 0 of 3 | 0 of 3 | 3 of 3 | 3 of 3 |
| Request with no form, each grader | 0 of 3 | 0 of 3 | 2 of 3 | 3 of 3 |
| Large map, each grader | 0 of 3 | 0 of 3 | 3 of 3 | 3 of 3 |
| Plan view, no part of the map | 3 of 3 | 3 of 3 | 6 of 6 | 6 of 6 |
| Trigger case, map of the states | not run | not run | 3 of 3 | 3 of 3 |

A script compared the large maps with the code: 60 of 60 routes had the right line in 6 of 6 maps. The hold suites showed no drop, base against head. Unit suite at the head: 1833 tests, OK, 15 skipped. Spend: 125.11 USD. The recipe changed in five rounds, and each round ran on two models.

Limits:

- A request such as "Show me the state machine of this code" started the skill in 1 of 6 Sonnet runs. On Opus it started in 6 of 6 runs. The docs name this limit.
- Two head outlines missed. One Sonnet outline gave line 16 for a route on line 15. One Opus outline had two lines in the wrong order.
- Two large maps can still differ in small parts of the flow tree, such as the name of a caller. Each line was true.
- The first text of the recipe leaked into one plan view on Sonnet. The pointer then moved to another section, and the plan view stayed clean in 12 of 12 runs.
- A route grader of the form cannot pass a map in another form, so the score leaves these graders out.
- The review loop ended at its round limit. Nobody reviewed the last edits of two documentation files. No blocking finding was open.
- The mermaid state diagram rule and the live view stay out. A skill cannot ship an editor plugin.

## Text of the key frames

The frames come from the 1080p stream. The image files are gone, so each block copies the view of the tool in one frame: the same lines, the same indent, and the same marks. The blocks leave out the webcam, the stream chat, and the tmux status line. The spaces between columns are read from the frame, so they are close but not exact. The tool and its screen belong to the host of the video. The text is a short transcription for study. `█` is the cursor block of Neovim. In the frames at 8:53 and 9:06, the first two columns hold the gutter line that the view draws. `[unreadable]` marks a word that the frame hides.

### 8:50, the tree of all state machines

```text
filter=""
launcher        apps/launcher/src/sm
  builds        apps/launcher/src/sm/machines/builds
    build       apps/launcher/src/sm/jobs/build
█ work-items    apps/launcher/src/sm/machines/work-items
    fixer       apps/launcher/src/sm/jobs/fixer
    reproducer  apps/launcher/src/sm/jobs/reproducer
reserve         apps/automation-client/src/sm/jobs/reserve
run             apps/automation-client/src/sm/jobs/run
  drive         apps/automation-client/src/sm/jobs/drive
    drive-action apps/automation-client/src/sm/jobs/drive-action
      next-action apps/automation-client/src/sm/jobs/next-action
      take-action apps/automation-client/src/sm/jobs/take-action
  walk          apps/automation-client/src/sm/jobs/walk
    walk-action apps/automation-client/src/sm/jobs/walk-action
    judge-action apps/automation-client/src/sm/jobs/judge-action
  diagnose      apps/automation-client/src/sm/jobs/diagnose
    diagnose-action apps/automation-client/src/sm/jobs/diagnose-action
  review        apps/automation-client/src/sm/jobs/review
    review-action apps/automation-client/src/sm/jobs/review-action
~
~
~
R=refresh · C=new agent · Ctrl-h=agents
:Oli
```

The machine names are white, and the folders are gray. The cursor block on `work-items` is light purple.

### 8:53, one job with its start state and branch table

```text
  machines › run › drive › drive-action › next-action
  next-action     job  apps/automation-client/src/sm/jobs/next-action/job.ts

  ▶ ask-director · start
    ask-director    model  as decision
      InvalidRequest | … 6 more errors ⇥ returned
    on name
    ├ done ⇥ set-done
    ├ wait ⇥ set-wait
┌─█ ├ move_pointer ⇥ locate-target
│   ├ click ⇥ set-click
│   └ keyboard_input → choose-keys
│
│ set-done · exit
│   set-done        computer  as action
│   end: done
│
│ set-wait · exit
│   set-wait        computer  as action
│   end: wait
│
│ set-click · exit
│   set-click       computer  as action
  R=refresh · C=new agent · Ctrl-h=agents · E=errors
  :Oli
```

The state names in the headers and the targets after `⇥` and `→` are salmon pink. The step names, the error names, the branch keys, and the end values are white. The roles, the kinds, `on name`, `end:`, and `… 6 more errors` are gray. The gutter line runs from the `move_pointer` row down past the bottom of the screen, toward the state `locate-target`.

### 8:55, the exit states and the error routes

```text
  └ keyboard_input → choose-keys

set-done · exit
  set-done        computer  as action
  end: done

set-wait · exit
  set-wait        computer  as action
  end: wait

set-click · exit
█ set-click       computer  as action
  end: click

locate-target · exit
  locate-target   computer  as action
    LocatorNotFound                          ⇥ target-not-found
    LocatorQuestionInvalid | … 8 more errors ⇥ locator-failed
    DecisionApiUnsupported                   ⇥ returned
  catch LocatorNotFound                          ⇥ target-not-found
  catch LocatorQuestionInvalid | … 8 more errors ⇥ locator-failed
  end: move
R=refresh · C=new agent · Ctrl-h=agents · E=errors
:Oli
```

The colors are the same as at 8:53. The arrows and the targets of the error rows and the catch rows are salmon pink, and the word `catch` is gray.

### 9:02, the view on the left and the source on the right

The frame has two panes, so it gets two blocks. The first block is the left pane, the view. Its file path is cut off at the edge of the pane.

```text
machines › run › drive › drive-action › next-action
next-action     job  apps/automation-client/src/sm/

▶ ask-director · start
  ask-director    model  as decision
    InvalidRequest | … 6 more errors ⇥ returned
  on name
  ├ done ⇥ set-done
  ├ wait ⇥ set-wait
  ├ move_pointer ⇥ locate-target
  ├ click ⇥ set-click
  └ keyboard_input → choose-keys

set-done · exit
  set-done        computer  as action
  end: done

set-wait · exit
  set-wait        computer  as action
  end: wait

set-click · exit
  set-click       computer  as action
R=refresh · C=new agent · Ctrl-h=agents · E=errors
:Oli
```

The second block is the right pane, the source in TypeScript. Its top four lines are a small window with the status line `[Scratch] [-]`. The numbers on the left are relative line numbers. The line `In progress...` is a progress message of the language server, and it covers one line of the source. The last line is the status line of the pane.

```text
 1  model step
 1  ask-director
 2
 3  Asks the director, [unreadable]
[Scratch] [-]
 3  // looks at.
 2  export type Opening = StateMachine.
    Value<HarnessValue | ChatValue | DeadlineValue
    | ScreenValue>;
 1
30  export const askDirector = StateMachine.model({
 1    id: "ask-director",
 2    does: "Asks the director, the slow model in
    its director style, from the held screens
    newest first, for the step's archetype move:
    done, wait, move_pointer, click or
    keyboard_input, with a sentence describing it,
    said as a line. A reply that [unreadable] no such move
    is noted on the action as [unreadable] and returned
    as ReplyInvalid.",
 3    as: "decision",
In progress... Analyzing 'steps.ts'Aan[unreadable]endenciess.
    ReplyInvalid],                                vtsls
<m/jobs/next-action/steps                         12%  CN
```

The colors of the view are the same as at 8:53. In the source, the keywords are blue, the strings are yellow, and the names of types and calls are white.

### 9:06, the jump arrow from a branch to its target state

```text
  machines › run › drive › drive-action › next-action
  next-action     job  apps/automation-client/src/sm/jobs/next-action/job.ts

  ▶ ask-director · start
    ask-director    model  as decision
      InvalidRequest | … 6 more errors ⇥ returned
    on name
    ├ done ⇥ set-done
┌─  █ wait ⇥ set-wait
│   ├ move_pointer ⇥ locate-target
│   ├ click ⇥ set-click
│   └ keyboard_input → choose-keys
│
│ set-done · exit
│   set-done        computer  as action
│   end: done
│
└▸set-wait · exit
    set-wait        computer  as action
    end: wait
                                       Completed Initia[unreadable]sconfig.json'
  set-click · exit                Completed Analyzing 'steps.ts[unreadable] dependencies
    set-click       computer  as action                                  vtsls ✔
  R=refresh · C=new agent · Ctrl-h=agents · E=errors
  :q
```

The colors are the same as at 8:53. The gutter line is thin and white, and it ends in a small arrow head at the header `set-wait · exit`. The three `Completed` and `vtsls` lines are messages of the language server on top of the view.

### 9:20, the job `run` with a branch on the action kind

```text
machines › run
run             job  apps/automation-client/src/sm/jobs/run/job.ts
on abort ⇥ stopped

▶ reserved · start
  read-action     computer  as reserved
  on action
  ├ drive → open-drive
  ├ setup → open-drive
  ├ walk → open-drive
  └ diagnose → judged

open-drive
  open-drive      computer  as driving
    JobFailed ⇥ unopened
  catch JobFailed ⇥ unopened
  on action
  ├ drive → drive
  ├ setup → drive
  └ walk → walk

drive
  drive           runs drive   as driven
R=refresh · C=new agent · Ctrl-h=agents · E=errors
```

The cursor block sits on the `▶` mark. The headers `open-drive` and `drive` have no role after them. The state names and the targets are salmon pink. The `⇥` arrows are yellow, and the `→` arrows are gray.

### 9:27, the job `build` with status marks

```text
machines › launcher › builds › build
build           job  apps/launcher/src/sm/jobs/build/job.ts
on abort ⇥ aborted

▶ room · start
  take-room       computer
    LedgerFailed ⇥ returned
  → cached

cached
  check-cached    computer
    CacheUnread ⇥ unchecked
  mark-cached     computer  ■ succeeded
  catch CacheUnread ⇥ unchecked
  on cached
  ├ cached end: already cached
  └ uncached ⇥ build

build · exit
  check-out       computer
    CheckOutFailed ⇥ failed
  mark-building   computer  ■ building
    NotFound | … 1 more error ⇥ failed
R=refresh · C=new agent · Ctrl-h=agents · E=errors
:Oli
```

The cursor block sits on the `▶` mark. The `■` squares are teal, and the status word after each square is white. The state names and the targets are salmon pink, and the `⇥` arrows are yellow.

### 9:33, the failure paths of `build`

```text
  cache-iso       computer
    CacheAddFailed ⇥ failed
  empty-release   computer
  mark-succeeded  computer  ■ succeeded
  catch CheckOutFailed | … 4 more errors ⇥ failed
  end: built

╎ only on catch CheckOutFailed | … 4 more errors
╎ failed · exit
╎   empty-release   computer
╎   mark-failed     computer  ■ failed
╎   end: failed

╎ only on catch CacheUnread
╎ unchecked · exit
╎   mark-failed     computer  ■ failed
╎   end: the cache could not be checked

╎ only on abort
╎ aborted · abort
╎   empty-release   computer
╎   mark-aborted    computer  ■ failed
╎ █ end: aborted
R=refresh · C=new agent · Ctrl-h=agents · E=errors
:Oli
```

Each failure path has a dashed bar on the left and a yellow `only on` header. The state names in the failure paths are orange. The `■` squares are teal, as at 9:27.

## Not confirmed

- The name of the tool and of the Neovim command. The command line shows only `:Oli`, and the tmux session is `oligarchy1`. The analysis looked at the frames from 8:38 to 9:48 and searched the web for a public repository. It found none.
- The `visualize` call and its JSON. Only the speech at 9:42 names them. No frame shows the call or the JSON.
- The meaning of each footer key. The frames show the labels only.
- That `StateMachine.model` is his own library. The frame shows the call, but not its import.
- That the base writes a working script that builds the map again on request. No probe ran for it.
- The behavior on a codebase far larger than 40 states, or on flows that are code and not data.
- The times of the captions. The automatic English captions put each line within about one second.
