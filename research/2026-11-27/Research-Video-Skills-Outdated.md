# Research: the video on outdated skill rules

The source is the video ["Everything You Know About Skills IS OUTDATED"](https://www.youtube.com/watch?v=e7TY56-yIvM) by Simon Scrapes, uploaded on October 1, 2026. The analysis ran in November 2026 on the auto captions of the video. An earlier review of the skills of this marketplace in October 2026 read the same video and the official page behind it. So this run judged each point again against the current skills. No point became a candidate.

## Summary of the source

The video retells the [best practices for skills](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices). Claude can preview a long reference file with `head -100`. So a reference file over 100 lines needs a contents list at the top. The detail of each step depends on how fragile the step is. A step that must not vary becomes a script. A skill gets a test on each model that runs it, and the author cuts the instructions that the model does not need. `SKILL.md` stays under 500 lines, and each reference file links one level deep from it. A long process gets a step list with a "return to step N" line. The output goes through a loop of test, fix, and repeat. A skill names each package that it needs. The video also asks to write the target model into the front matter.

## What was useful

No point became a candidate. The earlier review shipped these rules. Pull request [#77](https://github.com/Vasar007/vasar-plugins-marketplace/pull/77) added contents lists, direct links to each reference file, and a line for each dependency. The rules for new units in `CLAUDE.md` hold the rest: scripts for fixed steps, a run with and without the unit, and a new eval run for each new model. (corrected on December 24, 2026, see below)

## What was not useful

| Id | Point | Reason |
| --- | --- | --- |
| SK1 | Claude previews a long file with `head -100`. | It is a fact about the model, not a rule. The best practice page ties it to nested references, and SK2 and SK9 already answer it. |
| SK2 | A reference file over 100 lines gets a contents list. | `write-markdown` asks for the list, and issue [#74](https://github.com/Vasar007/vasar-plugins-marketplace/issues/74) added it to the long files. The owner closed the audit rule for it in issue [#269](https://github.com/Vasar007/vasar-plugins-marketplace/issues/269), because no eval run shows a gap. |
| SK3 | Set the degrees of freedom of each step. | Fragile steps of the large skills are scripts with unit tests. |
| SK4 | One skill mixes free steps and exact steps. | The workflow skills already mix exact command lists with steps of judgment. |
| SK5 | An exact step is a script, not more text. | The rules for new units already say so. |
| SK6 | Test the skill on each model that runs it. | A new eval model or a new main model starts a run of the main cases. See [Evals and testing](Evals-and-Testing). |
| SK7 | Cut instructions until the skill beats the run without it. | A unit that does not beat the run without it adds no value, by the rules for new units. |
| SK8 | Write the target model into the front matter. | The skills name no model on purpose, and the official pages have no such rule. |
| SK9 | `SKILL.md` stays under 500 lines, and each reference links one level deep. | The largest `SKILL.md` has 411 lines, and a scan found no support file that its entry file does not name. (corrected on December 24, 2026, see below) |
| SK10 | Split the reference files by domain. | The large skills already have one reference file for each area. |
| SK11 | Scripts run and do not load into the context. | The skills already use scripts in this way. |
| SK12 | A long process gets a step list with a "return to step N" line. | The build and migration loops name the step to go back to. |
| SK13 | Test the output, fix it, and repeat until it passes. | Each code skill builds until the build passes, with a stop after three tries. |
| SK14 | Claude suggests a new rule after a run, and a person approves it. | `kb:capture` and `promote-conventions` already do this. |
| SK15 | Put an install line next to each script. | Each skill names the tools that it needs. If a tool is missing, the skill stops or tells the user. It installs nothing on purpose. |

## What was done

Nothing, because no point became a candidate. Five long reference files still have no contents list. (corrected on December 24, 2026, see below) Their skills name the section to read, so a later edit of each file can add its list.

## Not confirmed

- The analysis did not fetch the best practice page again. It used a reading of the page from October 2026.
- The video says that the guide got "six more rules". The analysis found no change log on the page that shows it.
- No trace shows that Claude reads one of the five long files only in part.
- The analysis did not view the frames of the video, because the captions settle each point.

## Corrections of December 24, 2026

- Rules for new units: the page named `CLAUDE.md`. They are in `AGENTS.md` now.
- SK9: the largest `SKILL.md` has 400 lines now (`handle-sensitive-data`), not 411.
- Contents lists: the page counted five long reference files with no list. A scan of release 9.6.2 finds seven files over 100 lines with none, four in `dev-essentials` and three in `openbsd-style-docs`. The maintainer closed this rule in [issue 269](https://github.com/Vasar007/vasar-plugins-marketplace/issues/269), and it stays closed.
