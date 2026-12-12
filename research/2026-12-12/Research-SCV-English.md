# Research on the English SCV pack for StarCraft II

## Summary

The English pack lists four requests and one completion. Most choices cover acknowledgments.

- [Source and license](#what-the-source-is) and [point table](#point-table) explain the limits of the listing.
- [Candidates](#candidates) and [evidence gaps](#what-did-not-work) separate voice selection from distribution.

## What the source is

The search compared voice packs for two desktop clients on December 12, 2026.
The PeonPing [registry](https://github.com/PeonPing/registry/blob/05e71d202188a8556e19a2e49a396bcc90f3d494/index.json) led to [MrDoomBringer/openpeon-sc2-scv](https://github.com/MrDoomBringer/openpeon-sc2-scv/tree/07d04efcd9cc41cb5b5cfe794adc51bce34aa8b8).
Emmanuel (MrDoomBringer) supplies [sc2_scv 1.0.2](https://github.com/MrDoomBringer/openpeon-sc2-scv/blob/07d04efcd9cc41cb5b5cfe794adc51bce34aa8b8/openpeon.json) for these events.
The review covers the pack description, terms, event mapping and [file names](https://api.github.com/repos/MrDoomBringer/openpeon-sc2-scv/git/trees/07d04efcd9cc41cb5b5cfe794adc51bce34aa8b8?recursive=1) in this tree.
The [license file](https://github.com/MrDoomBringer/openpeon-sc2-scv/blob/07d04efcd9cc41cb5b5cfe794adc51bce34aa8b8/LICENSE) names Blizzard and claims a fan license. The [README](https://github.com/MrDoomBringer/openpeon-sc2-scv/blob/07d04efcd9cc41cb5b5cfe794adc51bce34aa8b8/README.md#credits) says the author recorded game audio.

The manifest at line 11 names [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) as its license.
That license calls for credit, a license link, a change notice for edits and noncommercial use.
The label gives no proof that the author controls the rights to each recording.
The [Blizzard video policy](https://www.blizzard.com/en-gb/legal/687de033-8e0a-4d0f-beda-b48712cb387f/blizzard-video-policy) addresses video productions.
The review found no grant from Blizzard for separate clip files in a plugin.
Keep all recordings out of the package. Copy no source text.

## Point table

The table counts references in the manifest. Each entry points to a file.
The manifest contains 44 entries, 44 distinct paths and 44 distinct declared hashes.
All 44 paths occur in the repository tree.

| Point | Verdict | Place or reason |
| --- | --- | --- |
| One file list per action. | in the design | The desktop design calls for an event manifest. |
| Choose a clip from several categories. | no change | The pack offers 21 acknowledgments and only one completion. Extra clips add little variety at the end of a turn. |
| Adopt the pack as a default. | no change | The registry lists version 1.0.1. The source manifest lists 1.0.2. A registry label cannot identify this revision. |
| Share the recordings under the manifest license. | no change | Rights to the recordings remain open. |

| Event key | References | Manifest line |
| --- | --- | --- |
| `session.start` | 2 | [16](https://github.com/MrDoomBringer/openpeon-sc2-scv/blob/07d04efcd9cc41cb5b5cfe794adc51bce34aa8b8/openpeon.json#L16) |
| `input.required` | 4 | [30](https://github.com/MrDoomBringer/openpeon-sc2-scv/blob/07d04efcd9cc41cb5b5cfe794adc51bce34aa8b8/openpeon.json#L30) |
| `user.spam` | 7 | [54](https://github.com/MrDoomBringer/openpeon-sc2-scv/blob/07d04efcd9cc41cb5b5cfe794adc51bce34aa8b8/openpeon.json#L54) |
| `task.acknowledge` | 21 | [93](https://github.com/MrDoomBringer/openpeon-sc2-scv/blob/07d04efcd9cc41cb5b5cfe794adc51bce34aa8b8/openpeon.json#L93) |
| `resource.limit` | 1 | [202](https://github.com/MrDoomBringer/openpeon-sc2-scv/blob/07d04efcd9cc41cb5b5cfe794adc51bce34aa8b8/openpeon.json#L202) |
| `task.error` | 8 | [211](https://github.com/MrDoomBringer/openpeon-sc2-scv/blob/07d04efcd9cc41cb5b5cfe794adc51bce34aa8b8/openpeon.json#L211) |
| `task.complete` | 1 | [255](https://github.com/MrDoomBringer/openpeon-sc2-scv/blob/07d04efcd9cc41cb5b5cfe794adc51bce34aa8b8/openpeon.json#L255) |

## Candidates

No new unit. The desktop design can take a private file for each action.
The [four original slots](https://github.com/BMayhew/claude-sound-hooks/tree/c562f8748289f2ce83b57f5fe4cf8932db2eef27/packs/sc-terran) give one choice each.
Count distinct voices and correct client identifications in a later trial with authorized clips.
A longer file list alone gives no proof of better recognition.

## What did not work

No audio ran or transferred. Nobody tested the declared hashes against the recordings.
The review excludes other packs, playback software and any claim about audio quality.
The source describes a game voice. That description alone cannot authenticate a clip.
