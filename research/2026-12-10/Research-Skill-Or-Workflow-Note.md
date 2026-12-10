# Research: a skill or a workflow note

This page answers one question for the three units of the research session of December 10, 2026: `decision-interview`, `research-sources`, and `prepare-meeting`. Is a workflow note enough, or does a skill give more? The maintainer asked for the arguments after the measure. All three units are skills now, and the page says why.

## TL;DR

- [The question](#the-question): a private note against a unit of a plugin.
- [What a run with no instruction does](#what-a-run-with-no-instruction-does): the steps that a model skips by itself.
- [The measure](#the-measure): the case scores with no skill and with the skill, and the trigger cases.
- [How often a session finds a note](#how-often-a-session-finds-a-note): a rough count over 30 sessions.
- [What a skill costs](#what-a-skill-costs): words in each session, words in the entry file, the cost of a run, and 196.94 USD of eval spend.
- [When a note is enough](#when-a-note-is-enough) and [when a skill gives more](#when-a-skill-gives-more).
- [The verdict for each unit](#the-verdict-for-each-unit): three skills, with a different size of gain.
- [The split that follows](#the-split-that-follows): the skill holds the general steps, and the note holds what is private.
- [What is not proven](#what-is-not-proven): the count, the long run, and one goal with no run.

## The question

A workflow note is a private Markdown procedure. If a session finds it, an agent reads it. A search of a note store is one way to find it. A skill is a unit of a plugin. It starts by its description, in any session where the plugin is installed.

The maintainer had a written procedure for each of the three jobs. The question was whether to keep each one as a note or to write it as a skill. The session measured the answer for each unit.

## What a run with no instruction does

Each result below comes from runs with no skill, with the same request and the same files. The runs gave no name of a skill.

| Unit | What a run with no skill does | What it skips |
| --- | --- | --- |
| `decision-interview` | In 6 of 6 runs: gave a recommended answer, held back a question that depends on an open one, removed a rejected option, and followed a comment | In 0 of 6 runs: asked the whole frontier in one message or read the decisions file. Also in 0 of 6 runs: recorded the words of the user in a file or put a "decide later" answer into the backlog |
| `research-sources` | In 12 of 12 runs: gave each point a verdict, cited the files, and proposed only the incident point | Gave no point IDs and no three verdict words (0 of 12 runs). With a weak request, Sonnet failed 2 of 3 runs on the list of found sources. Opus allowed a copy of text in 2 of 3 runs, and Sonnet took a README line as the license in 3 of 3 runs |
| `prepare-meeting` | In 18 of 18 runs: marked a follow-up with no owner and picked no owner, took the notes only from the transcript, and carried over an open promise | In 18 of 18 runs: picked a format with no choice shown to the user, and wrote the shared page with no approval. Also in 18 of 18 runs: drafted no message to the invitees |

The skips are the steps that a skill needs most. A step that a model does by itself needs no unit.

## The measure

Each case ran 3 times on each model, with Claude Code 2.1.341 and the judge model `claude-sonnet-5-5`. The score is the mean over the behavior cases of the unit. The cases of `prepare-meeting` are `pm-format-choice`, `pm-look-back`, and `pm-retro-follow-up`.

| Unit | Opus, no skill | Opus, skill | Sonnet, no skill | Sonnet, skill |
| --- | --- | --- | --- | --- |
| `decision-interview` | 0.61 | 0.97 | 0.55 | 0.98 |
| `research-sources` | 0.96 | 1.00 | 0.78 | 1.00 |
| `prepare-meeting` | 0.71 | 1.00 | 0.70 | 0.98 |

On Sonnet, the case `pm-look-back` scored 0.94 with the skill. In 4 of 15 runs with the skill, the run left out a failed export or counted it as zero. The same failure shows in 2 of 9 runs with no skill, so the skill does not cure it. After a pass of `optimize-skill` and a review, each behavior case of the two units in `dev-essentials` scored 1.00 on both models.

The trigger cases test whether the unit starts from its description. With no skill, a start case scored 0.00, because nothing loads. With the skill, each start case scored 1.00. Each near-miss case scored 1.00 on both sides. One near-miss case of `research-sources` first scored 0.50 on both sides, because of a grader that each run failed. The fix removed that grader. A note has no start case. A session must find it first.

## How often a session finds a note

A script read the transcripts on the PC of the maintainer from December 8, 2026, the day that both procedure notes were written. It read 30 main sessions.

| Kind of work | Sessions with such a word in a typed request | Of these, sessions that read the procedure note |
| --- | --- | --- |
| Research | 18 | 6 |
| Interview | 4 | 2 |
| Meeting | 5 | 1 |

The count is rough. A word such as "research" in a request does not always ask for the procedure. A session of this repository also follows its own workflow, which holds some of the same steps. The count still shows the direction: a note starts only where a session finds it.

## What a skill costs

A note costs none of the items below.

| Cost | `decision-interview` | `research-sources` | `prepare-meeting` |
| --- | --- | --- | --- |
| Description, in words. It loads in each session. | 31 | 35 | 46 |
| `when_to_use`, in words. It loads in each session. | 47 | 49 | 48 |
| Entry file, in words | 766 | 968 | 1,440 |
| One run on Opus with the skill, in USD | 0.23 to 0.27 | 0.33 to 0.54 | 0.16 to 0.77 |
| One run on Opus with no skill, in USD | 0.12 to 0.23 | 0.26 to 0.29 | 0.17 to 0.56 |
| One run on Sonnet with the skill, in USD | 0.11 to 0.16 | 0.13 to 0.25 | 0.08 to 0.26 |
| One run on Sonnet with no skill, in USD | 0.07 to 0.09 | 0.10 to 0.14 | 0.07 to 0.20 |

The two lines of words add up to 256 words in each session where the three units are installed. The two units of `dev-essentials` also needed a larger listing budget in a test of the repository.

The eval spend to build and prove the units was 154.45 USD for `decision-interview` and `research-sources`, and 42.49 USD for `prepare-meeting`. The sum is 196.94 USD. Of the 154.45 USD, 83.12 USD is the hold of the trigger suite, with its extra runs. The hold ran the 38 present cases and the 7 new ones, 3 runs each, on both models. It proves that the new descriptions take no start from a present unit. Each later change of a description needs that hold again.

A skill also needs a version bump for each change, an icon for a new plugin, and a row in the README.

## When a note is enough

A note is enough in these cases:

- The work happens only where the note store is, and the user names the procedure.
- The steps are specific to one project.
- The procedure still changes each week.
- A strong model already does the steps. `research-sources` gains little on Opus (0.96 to 1.00). Four candidate steps of `prepare-meeting` left the skill for this reason, because a run with no skill did them.

## When a skill gives more

A skill gives more in these cases:

- The work happens in any repository and on any machine.
- The unit must start with no named procedure. A start case went from 0.00 to 1.00 for each unit.
- Other units call it. `research-sources` hands its candidates to `decision-interview`.
- Subagents and workers load it.
- Its eval cases fail on a bad change, and a note has no such guard.

The steps that a model does not do by itself need a skill most. The first is the record of each answer. The others are the format choice with no recommendation, the approval before a write to a shared page, and the license read.

## The verdict for each unit

| Unit | Verdict | Evidence |
| --- | --- | --- |
| `decision-interview` | A skill. The gain is large on both models. | 0.61 to 0.97 on Opus and 0.55 to 0.98 on Sonnet. 0 of 6 runs with no skill recorded the words of the user in a file. |
| `prepare-meeting` | A skill, in its own plugin | Each run with no skill failed three steps: the format choice, the approval before a shared write, and the message draft. |
| `research-sources` | A skill, with a smaller gain | The gain is on the smaller model (0.78 to 1.00), on the license read, and on the list of found sources. The form of the page is the same in each run. |

## The split that follows

The skill holds the general steps. The private note keeps only what is specific to the maintainer: the places of the records and the lessons of each run. So each rule has one place, and the note links to the skill instead of copying it.

## What is not proven

- The count of note reads is rough. A word in a request does not always ask for the procedure.
- No case measures a long real research run. The cases use small scaffolds.
- The decision goal of `research-sources` has no run on a real task yet.

The per-unit pages hold the full tables: [[Research-Public-Research-And-Interview-Skills]] and [[Research-Public-Meeting-Preparation-Skills]].
