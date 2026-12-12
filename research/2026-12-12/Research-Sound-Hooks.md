# Research on Claude Sound Hooks

A local sound control can affect other hooks. In this source, even mute removes whole lists of handlers. The review found no basis for a direct installation on Windows.

## Summary

- [Source and code license](#what-the-source-is)
- [Point table](#point-table)
- [Candidate and test](#candidates)
- [Limits](#not-confirmed)
- [Audio rights](#audio-rights) cover all seven packs.

## What the source is

BMayhew published [Claude Sound Hooks](https://github.com/BMayhew/claude-sound-hooks/tree/c562f8748289f2ce83b57f5fe4cf8932db2eef27) for Claude Code on macOS. This review covers the [February 27 commit](https://github.com/BMayhew/claude-sound-hooks/commit/c562f8748289f2ce83b57f5fe4cf8932db2eef27) of 2026. The review on December 12, 2026 covered all seven text files and the [complete file list](https://api.github.com/repos/BMayhew/claude-sound-hooks/git/trees/c562f8748289f2ce83b57f5fe4cf8932db2eef27?recursive=1). The tree has no test suite. No source code ran.

The README credits [a post](https://x.com/delba_oliveira/status/2020515010985005255) as inspiration. It links to [jq](https://jqlang.github.io/jq/) and [Claude Code](https://code.claude.com/docs/en/hooks). Bash runs the scripts. They use jq to edit JSON and `afplay` to play clips on macOS. The [skill](https://github.com/BMayhew/claude-sound-hooks/blob/c562f8748289f2ce83b57f5fe4cf8932db2eef27/skill/SKILL.md) asks the model to call the script.

The tree has no license file. The text gives no permission to reuse the code or the skill. Under [GitHub guidance](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository#choosing-the-right-license), public access alone gives no basis for a copy into the MIT package. Use the ideas in new code. Credit the project as inspiration. Credit alone gives no permission to copy. Each audio file needs separate evidence of rights.

## Audio rights

Each row covers all four files under `packs/<name>/`.
The names before the extension are `notification`, `prompt-submit`, `session-start` and `stop`.
The [README, lines 50 to 65](https://github.com/BMayhew/claude-sound-hooks/blob/c562f8748289f2ce83b57f5fe4cf8932db2eef27/README.md#L50-L65) describes six packs.
The labels below describe the claims in that text. They do not prove the origin of a recording.

| Pack | Files | Evidence and missing rights |
| --- | --- | --- |
| `claude-created` | 4 WAV | The author says AI made the effects. No generation terms or grant accompany them. |
| `nintendo-like` | 4 WAV | A style label gives no source for a sample or license for reuse. |
| `office-michael` | 4 WAV | The label refers to a TV character. No permission from a rights holder appears. |
| `sc-terran` | 4 WAV | The author names StarCraft. No game edition, recording source or license appears. |
| `wow-peasant` | 4 WAV | The author names World of Warcraft. No grant covers these clips. |
| `wow-peon` | 4 WAV | The author names World of Warcraft. No grant covers these clips. |
| `lightsaber` | 4 MP3 | The README omits this pack. The [commit message](https://github.com/BMayhew/claude-sound-hooks/commit/fd5b0bd1e7968886ab42f7714bde51652e99750c) calls the folder empty. The tree lists four files with no license. |

No license file appears in the tree. The text files and commit messages give no grant for these clips.
[GitHub explains the scope of public access](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository).
A future license for code also needs a separate review of the rights to each recording.

### Blizzard terms

The [Blizzard agreement](https://www.blizzard.com/en-gb/legal/08b946df-660a-40e4-a072-1fbde65173b1/blizzard-end-user-license-agreement) dates from March 21, 2024.
Its ownership clause includes platform sounds and recordings. Its clause on derivative works limits copies subject to section 1.B.
The [video policy](https://www.blizzard.com/en-gb/legal/2068564f-f427-4c1c-8664-c107c90b34d5/blizzard-video-policy) covers community videos.
The [legal FAQ](https://www.blizzard.com/en-gb/legal/28d5ebbf-c245-4408-8ba9-043dd5f056bf/blizzard-legal-faq) addresses fan sites and music that uses samples.
None of these provisions gives clear permission to ship separate clips in a plugin.
The review does not establish a right to extract, download or use a given clip in private.

## Point table

The line numbers refer to the commit above. I use `I` for [install.sh](https://github.com/BMayhew/claude-sound-hooks/blob/c562f8748289f2ce83b57f5fe4cf8932db2eef27/install.sh), `S` for [scripts/sound-pack.sh](https://github.com/BMayhew/claude-sound-hooks/blob/c562f8748289f2ce83b57f5fe4cf8932db2eef27/scripts/sound-pack.sh) and `U` for [uninstall.sh](https://github.com/BMayhew/claude-sound-hooks/blob/c562f8748289f2ce83b57f5fe4cf8932db2eef27/uninstall.sh).

| Point | Verdict | Place or reason |
| --- | --- | --- |
| The skill sends list, status and control requests to Bash. | no change | `skill/SKILL.md:12-38`. Local controls need no model. |
| Setup requires jq and a Claude directory. | no change | `I:13-21`. Neither condition selects a Windows PC. |
| Setup copies a skill and a script into the user profile. | no change | `I:25-34`. The copies can replace earlier files with the same names. |
| Setup copies all packs except those with an existing folder. | no change | `I:36-47`. Leave private files in place. |
| Setup preserves the voice and volume on a repeat run. | in the design | `I:51-57`. The proposed design already calls for this. |
| New users get sound by default. | no change | `I:59-61`. Each desktop needs explicit permission. |
| One table pairs four Claude events with file names. | candidate | `S:10-11`. The proposed design maps the events of each client to common actions. |
| All events share one active pack. | no change | `S:3-11,43-46`. Two clients need distinct choices. |
| One switch controls playback. | in the design | `S:171-180`. The design already includes mute. |
| The volume test accepts a 1 with any decimal part. | no change | `S:157-161`. The rule accepts `1.5`. Require a number from 0 to 1. |
| The script takes the first match for any extension. | no change | `S:58-63`. A stray `stop.txt` can win. Use exact manifest entries. |
| Setup skips missing files. The switch requires all four. | no change | `I:82-85`, `S:127-132`. A missing clip can silence one action alone. |
| The script strips whitespace and writes a command with an unquoted path. | no change | `S:20,63-67`. A space can split the path. Pass one file argument. |
| Setup replaces the whole list for each event. | no change | `I:91-96`, `S:67-70`. A second user handler for that event can disappear. |
| Mute deletes the event keys. | no change | `S:73-83,177-180`. Mute must leave other handlers intact. |
| A pack change writes state before it updates the handlers. | no change | `S:134-140`. A failed update can leave the old voice active despite a success message. |
| Removal deletes all four event keys and the whole pack folder. | no change | `U:12-23,40-47`. A private pack can disappear. Never use this for migration. |
| The skill assumes four WAV files per pack. | no change | `skill/SKILL.md:8`. The tree includes four MP3 files in `lightsaber`, absent from `README.md:58-65`. |
| The hooks run the player directly. | no change | `I:87-91`. No Windows player or Codex adapter appears in the source. |

## Candidates

[PR 472](https://github.com/Vasar007/vasar-plugins-marketplace/pull/472) added [[Plugin-desktop-sounds]]. Tests used a substitute player. Live alerts remain untested.

Give each client its own event map and private pack choice. Use one local player with mute and volume controls. Keep the public package silent until the user selects a PC. The two references are [Claude Code hooks](https://code.claude.com/docs/en/hooks) and [Codex hooks](https://learn.chatgpt.com/docs/hooks). Both list `Stop`. Start there. A Claude `Notification` entry alone gives no evidence of an equivalent Codex event.

The smallest test uses two copies of one profile with a second handler for `Stop`. Compare the current setup with the local design on identical events. A fake player records the client, clip key and volume. Each client must select a different voice once. Repeat setup. Mute the player, update it and remove it. Preserve the other handler and the private files at each step. If an old sound handler remains, two players can start. Stop setup on an ambiguous match.

Direct installation fails the platform test on paper. It adds a skill description, Bash and jq requirements, profile writes and a macOS player. It adds no Codex route. A port still needs new code and permission for any copied text. The local design needs two event maps and avoids an extra model prompt. No measured gain justifies an outside install.

Test setup and removal on separate profiles. After a catalog sync, other hosts must stay silent.

## Not confirmed

This source review ran no playback test or model evaluation. The tree establishes file names only. This review did not read or play any audio. It found no guarantee of maintenance and did not assess the post that inspired the source.
