# Plugin: meetings

`meetings` prepares a work meeting with an agent. You pick the format of the meeting, and the agent writes one prep file for that format. After the meeting, it writes the follow-up from the transcript or from your notes. It is in the group `workplace`. Its source is in [`workplace/meetings`](https://github.com/Vasar007/vasar-plugins-marketplace/tree/main/workplace/meetings). The plugin is at version 0.1.0. It has no hook and no dependency on another plugin.

Install it:

```text
/plugin install meetings@vasar-plugins-marketplace
```

## The skill

The plugin has one skill, `prepare-meeting`. It starts from its description, so you do not need to name it. Typical requests are "prepare my 1:1 with Alex", "prepare the design review", "get me ready for the retro", and "do the follow-up of the meeting".

The skill works in four steps:

1. It names the type of the meeting and shows the formats of that type. It recommends no format unless you ask, and it writes no file before you pick one.
2. It writes one prep file for each meeting. The meeting part is first and short, because it is the plan that you follow in the meeting. The appendices are last.
3. It drafts a shared page, a tracker item, or a message into the prep file first. It writes to a shared place only after you approve the draft.
4. After the meeting, it adds the decisions, the follow-ups, and the open points to the same prep file. A follow-up with no date stays as it is. It drafts the message to the invitees, and you send it.

The skill collects facts and drafts text. You decide. It never decides a rating, a promotion, or an employment action. A prep file about a person is private: the skill never commits it or publishes it.

## Parameters

The skill takes each input from your request or from the rules files of the project. These are `AGENTS.md`, `CLAUDE.md`, and `.claude/CLAUDE.md`, each one that exists. If an input that a step needs is missing, it asks one short question. The inputs are:

- The meeting: the subject or the person, the type, and the date.
- Your role: organizer or participant.
- The length of the meeting.
- The period that a look back or an assessment covers.
- The prep folder, with one folder for each person.
- The sources: the tracker, the code host, the notes of earlier meetings, and the team pages.
- The done states and the item types that are not work of the person.
- An optional file with the facts of your employer.

The skill names a tool only by its kind, for example "the tracker".

## Reference files

The skill reads the reference file of the meeting type that you pick:

- `team-meetings.md`: the standup, a decision, a design review, a retrospective, an incident review, and a meeting with managers or stakeholders.
- `weekly-one-on-one.md`: the weekly 1:1 sync.
- `look-back-one-on-one.md`: the 1:1 with a look back on a period.
- `assessment-talks.md`: the talks of a review cycle.
- `people-meetings.md`: the career, feedback, and hard talks, the skip-level meeting, onboarding, the stay and exit interviews, and the hiring interview.
- `employer-facts-template.md`: the form of the optional file with the facts of an employer, such as a rating scale or the dates of a review cycle.

## Why a skill

With no skill, a run picked a format and wrote the file with no choice shown (18 of 18 runs). It wrote a shared page at once (18 of 18 runs) and drafted no message to the invitees (18 of 18 runs). The mean case score went from 0.71 to 1.00 on Opus and from 0.70 to 0.98 on Sonnet. See [[Research-Public-Meeting-Preparation-Skills]] and [[Research-Skill-Or-Workflow-Note]].

## Limits

- The skill marks each claim about a person with no evidence `unconfirmed:`, and it says where it looked.
- No case ran on a real tracker. The cases use small scaffolds.

## See also

The [README of the repository](https://github.com/Vasar007/vasar-plugins-marketplace/blob/main/README.md) lists the plugin in its table. The page [Installing and updating](https://github.com/Vasar007/vasar-plugins-marketplace/blob/main/docs/installing.md) gives the shell form of the install.
