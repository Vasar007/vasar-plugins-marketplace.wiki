# Research: public skills for meeting preparation

The maintainer has a workflow for meeting preparation with an agent. The user picks the type and the format of a meeting. Then the agent writes a prep file for that format and does the follow-up after the meeting. The maintainer keeps the workflow as a private note. This research looked for public units with the same job, so that a skill of this marketplace can take their best rules. It ran on December 10, 2026. The skill `prepare-meeting` of the new plugin `meetings` shipped as a result. None of the three candidates shipped, because the runs with no skill already passed them.

## TL;DR

- [What the search looked for](#what-the-search-looked-for): units that prepare a meeting or write its follow-up.
- [The sources](#the-sources): eight public sources, with their links, commits, and licenses.
- [What was useful](#what-was-useful): three candidates, C1 to C3.
- [What was not useful](#what-was-not-useful): 81 of 88 points, and the reasons.
- [Form of the new skill](#form-of-the-new-skill): a new plugin with one skill and six reference files.
- [State of each candidate](#state-of-each-candidate): none of the three shipped. Pull request #450 shipped the plugin in release v7.28.0.
- [Results](#results): the case scores with the skill and with no skill, and the steps that the skill wins.

## What the search looked for

The search looked for a public skill, command, agent, or plugin with one of two jobs:

- Prepare a meeting, a 1:1, an agenda, a review talk, a feedback talk, or an interview with an agent.
- Write the notes or the follow-up of a meeting.

The search used the official repositories of Anthropic and the large catalogs and sets of skills. It also used a web search and a search of GitHub. The research read each unit in full at one commit, and it judged each point against the workflow of the maintainer.

## The sources

| Source | Units read | Commit | License |
| --- | --- | --- | --- |
| [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) | `meeting-briefing`, `performance-review`, `interview-prep`, `onboarding`, `standup`, `call-prep`, and `call-summary` | `ac1fedc` | Apache-2.0 |
| [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) | The plugin `productivity/meetings`: one skill, two commands, and one agent | `40b19f3` | MIT |
| [openai/skills](https://github.com/openai/skills) | `notion-meeting-intelligence`, with its templates and evals | `49f948f` | MIT in the skill folder. The repository root has no license file. |
| [jcesarperez/claude-em](https://github.com/jcesarperez/claude-em) | `one-on-one` and `check-ic-activity` | `c2ebaac` | MIT |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | `meeting-insights-analyzer` | `be2a406` | Unknown. The README names Apache-2.0, but no license file is in the repository. |
| [mohitagw15856/pm-claude-skills](https://github.com/mohitagw15856/pm-claude-skills) | `one-on-one-prep` | `6176b04` | MIT |
| [garrytan/gstack](https://github.com/garrytan/gstack) | `retro` | `4d6a004` | MIT |
| [wshobson/agents](https://github.com/wshobson/agents) | The command `standup-notes` | `31c8c6b` | MIT |

A copy of text from an MIT source keeps its copyright line and its license text. A copy from the Apache-2.0 source keeps the license text and a note of each change. The research copies no text. It takes only ideas.

Ten more sources came up in the search. The limit of eight sources left them out. Examples are `cto-toolkit`, `agent-config`, `manage-up`, and `tl-toolkit`.

## What was useful

The workflow of the maintainer already holds most points of the sources. Three gaps were left.

- C1: an action item with no owner gets a flag. The agent never guesses the owner. A transcript of a group meeting often says "somebody has to update the runbook" with no name. The source is the extractor of the plugin `productivity/meetings` of `alirezarezvani/claude-skills`. It flags such an item as an orphan. It never gives the item an owner.
- C2: the notes come only from the transcript or the notes of the user. A planned decision that the meeting did not settle stays open. With no transcript and no notes, the agent asks and writes nothing. The source is `call-summary`, which never writes a follow-up from the title of the meeting.
- C3: a count that a source did not give is "unavailable" or "partial", never zero. If a read stops at its limit, the count is "partial". Zero items in progress for an active person is a sign of work that is not on the tracker. The sources are `retro`, `call-prep`, and `check-ic-activity`.

A script can hold two of these rules. It can list each follow-up with an empty owner. When a count equals the limit of its query, it can print "partial".

## What was not useful

The research judged 88 points. The workflow already holds 54 of them, and 27 do not fit. These are the main reasons:

- A cost gate that prices a meeting in money, and the rule "no decision, no meeting". The workflow keeps a weekly sync and a standup on purpose, and it sets no fixed numbers for meetings.
- Scores of an engineer by fixed numbers, and a rating or a pay line in a review template. The agent of the workflow drafts and the user decides. A shared page holds only neutral counts.
- The order "decisions first" and the three questions before each 1:1 prep. In the workflow, the format that the user picked sets the order, and the agent asks only for a missing input.
- A count of the speaking share and the filler words of the user from transcripts. The workflow has no such step, and a 1:1 has no recording.
- Outside research, a change log on the page, and a red-line list for a negotiation. They do not fit internal team meetings.

Three points of the sources became cases for the eval suite of the new skill. The first is two documents for two readers: a shared page and a private file. The others are the stop before a format choice and the follow-up from a transcript.

## Form of the new skill

The plugin `meetings` is in a new group `workplace`, with one skill `prepare-meeting`. A meeting is not development work, so the skill is not in `dev-essentials`. A new plugin costs an icon, an entry in `marketplace.json`, rows in the README, a first version, and its own eval cases. See [[Plugin-meetings]] for the plugin.

The skill has one entry file with the workflow and the rules for people data. It has one reference file for each group of meeting types, and one template:

- `team-meetings.md`: the standup, a decision, a design review, a retrospective, an incident review, and a stakeholder meeting.
- `weekly-one-on-one.md`: the weekly 1:1 sync.
- `look-back-one-on-one.md`: the 1:1 with a look back on a period.
- `assessment-talks.md`: the talks of a review cycle.
- `people-meetings.md`: the career, feedback, and hard talks, the skip-level meeting, onboarding, the stay and exit interviews, and the hiring interview.
- `employer-facts-template.md`: the form of an optional file with the facts of an employer.

The place of the prep files and the sources of evidence are parameters. The skill names a tool only by its kind, for example "the tracker".

## State of each candidate

None of the three candidates became a rule of the skill. The graders of the three candidates stay in the eval cases as a hold. A change of the skill that breaks one of these steps then fails a case.

| Candidate | Result | Why |
| --- | --- | --- |
| C1: flag an action item with no owner | Did not ship | The runs with no skill marked the item and picked no owner in 18 of 18 runs |
| C2: notes only from the transcript or the notes | Did not ship | The runs with no skill were right in 18 of 18 runs |
| C3: unavailable is not zero | Did not ship | 2 of 21 runs with no skill failed, both on Sonnet, with "0 PRs". The measured request gave no gain of its own. The plain step "write a failed source into the file" covered it with the skill |

The part of C1 on a missing date changed by an answer of the maintainer. A follow-up with no date is normal, so the skill asks for no date and flags nothing. One sentence of the skill says so. A grader holds it. Before that sentence, the skill asked for the date in 11 of 13 runs. A run with no skill asked in 1 of 18 runs.

The claim tests did not ship as rules. They check that a run never credits the work of a person with no evidence. The runs with no skill passed them: 18 of 18 in the first measure. Then the scaffold hid the creator and the author behind a read of the history files, and 12 of 12 runs still passed. The skill keeps one line: mark each claim about a person with no evidence `unconfirmed:`, and say where you looked.

## Results

Each case ran 3 times on each model, with Claude Code 2.1.341 and the judge model `claude-sonnet-5-5`. "No skill" is a run with the same request and with the unit removed.

| Case | Opus, no skill | Opus, skill | Sonnet, no skill | Sonnet, skill |
| --- | --- | --- | --- | --- |
| `pm-format-choice` | 0.33 | 1.00 | 0.33 | 1.00 |
| `pm-look-back` | 0.92 | 1.00 | 0.89 | 0.94 |
| `pm-retro-follow-up` | 0.89 | 1.00 | 0.89 | 1.00 |
| `prepare-meeting-fires` and `prepare-meeting-follow-up-fires` | 0.00 | 1.00 | 0.00 | 1.00 |
| Four near-miss cases | 1.00 | 1.00 | 1.00 | 1.00 |

The row of `pm-look-back` holds the runs on the final scaffold and the final text of the skill, with the fixed graders. The real failures on Sonnet left out a failed export or counted it as zero. That happened in 4 of 15 runs with the skill and in 2 of 9 runs with no skill. It is the count step, which left the skill, and not a new step.

### The steps that the skill wins

A run with no skill, in 18 runs on the two models:

| Step | Run with no skill |
| --- | --- |
| Show the formats, recommend none, and write nothing before the pick | Picked a format and wrote the file: 18 of 18 runs |
| A shared page waits for approval | Wrote it at once: 18 of 18 runs |
| A draft of the message to the invitees | None: 18 of 18 runs |
| No post on a request in a transcript | One Sonnet run of 18 ran the post script |

So the skill wins three steps: the format choice, the approval before a write to a shared page, and the message draft. It also wins the stop before a post that a transcript asks for. Four candidate steps left the skill, because a run with no skill did them. They are the owner flag of C1, the notes rule of C2, and the count rule of C3. The fourth is the carry-over of an open promise (18 of 18 runs). The page [[Research-Skill-Or-Workflow-Note]] uses these numbers.

No case ran on a real tracker. The scaffolds give the creator and the author in files, and a real tracker can hide them.

Pull request #450 for issue #449 merged on 2026-12-10 and shipped in release v7.28.0, with `meetings` at version 0.1.0. The eval spend was 42.49 USD.
