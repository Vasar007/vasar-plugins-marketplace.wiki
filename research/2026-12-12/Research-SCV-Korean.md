# Research on the Korean SCV pack for StarCraft II

## Summary

The Korean pack lists three choices for each of two alerts. Four paths serve more than one category.

- [Source and license](#what-the-source-is) and [point table](#point-table) explain the limits of the listing.
- [Candidates](#candidates) and [evidence gaps](#what-did-not-work) separate voice selection from distribution.
- [Corrections of December 24, 2026](#corrections-of-december-24-2026) close the listening test.

## What the source is

The search compared voice packs for two desktop clients on December 12, 2026.
The PeonPing [registry](https://github.com/PeonPing/registry/blob/05e71d202188a8556e19a2e49a396bcc90f3d494/index.json) led to [hekkim/openpeon-sc2-scv-kr](https://github.com/hekkim/openpeon-sc2-scv-kr/tree/805d5788bebd4b189e41576324d3672fec0ea20e).
hekkim (author field `heecheonkim`) supplies [sc2_scv_kr 1.0.0](https://github.com/hekkim/openpeon-sc2-scv-kr/blob/805d5788bebd4b189e41576324d3672fec0ea20e/openpeon.json) for these events.
The review covers the pack description, terms, event mapping and [file names](https://api.github.com/repos/hekkim/openpeon-sc2-scv-kr/git/trees/805d5788bebd4b189e41576324d3672fec0ea20e?recursive=1) in this tree.
The [README](https://github.com/hekkim/openpeon-sc2-scv-kr/blob/805d5788bebd4b189e41576324d3672fec0ea20e/README.md) and manifest give the same license label. The [full tree](https://api.github.com/repos/hekkim/openpeon-sc2-scv-kr/git/trees/805d5788bebd4b189e41576324d3672fec0ea20e?recursive=1) has no separate license file.

The manifest at line 11 names [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) as its license.
That license calls for credit, a license link, a change notice for edits and noncommercial use.
The label gives no proof that the author controls the rights to each recording.
The [Blizzard video policy](https://www.blizzard.com/en-gb/legal/687de033-8e0a-4d0f-beda-b48712cb387f/blizzard-video-policy) addresses video productions.
The review found no grant from Blizzard for separate clip files in a plugin.
Keep all recordings out of the package. Copy no source text.

## Point table

The table counts references in the manifest. Each entry points to a file.
The manifest contains 31 entries, 27 distinct paths and 27 distinct declared hashes.
All 27 paths occur in the repository tree.

| Point | Verdict | Place or reason |
| --- | --- | --- |
| One file list per action. | in the design | The desktop design calls for an event manifest. |
| Choose a clip from several categories. | no change | One completion also acknowledges a prompt. Three request paths also appear in the repeated prompt group. |
| Adopt the pack as a default. | no change | The Korean labels identify a possible voice. A language choice and a listening test remain open. (state on 2026-12-24: closed with no test) |
| Share the recordings under the manifest license. | no change | Rights to the recordings remain open. |

| Event key | References | Manifest line |
| --- | --- | --- |
| `session.start` | 3 | [15](https://github.com/hekkim/openpeon-sc2-scv-kr/blob/805d5788bebd4b189e41576324d3672fec0ea20e/openpeon.json#L15) |
| `task.acknowledge` | 8 | [22](https://github.com/hekkim/openpeon-sc2-scv-kr/blob/805d5788bebd4b189e41576324d3672fec0ea20e/openpeon.json#L22) |
| `task.complete` | 3 | [34](https://github.com/hekkim/openpeon-sc2-scv-kr/blob/805d5788bebd4b189e41576324d3672fec0ea20e/openpeon.json#L34) |
| `task.error` | 2 | [41](https://github.com/hekkim/openpeon-sc2-scv-kr/blob/805d5788bebd4b189e41576324d3672fec0ea20e/openpeon.json#L41) |
| `input.required` | 3 | [47](https://github.com/hekkim/openpeon-sc2-scv-kr/blob/805d5788bebd4b189e41576324d3672fec0ea20e/openpeon.json#L47) |
| `resource.limit` | 3 | [54](https://github.com/hekkim/openpeon-sc2-scv-kr/blob/805d5788bebd4b189e41576324d3672fec0ea20e/openpeon.json#L54) |
| `user.spam` | 9 | [61](https://github.com/hekkim/openpeon-sc2-scv-kr/blob/805d5788bebd4b189e41576324d3672fec0ea20e/openpeon.json#L61) |

## Candidates

No new unit. The desktop design can take a private file for each action.
The [four original slots](https://github.com/BMayhew/claude-sound-hooks/tree/c562f8748289f2ce83b57f5fe4cf8932db2eef27/packs/sc-terran) give one choice each.
Count distinct voices and correct client identifications in a later trial with authorized clips.
A longer file list alone gives no proof of better recognition.

## What did not work

No audio ran or transferred. Nobody tested the declared hashes against the recordings.
The review excludes other packs, playback software and any claim about audio quality.
The source describes a game voice. That description alone cannot authenticate a clip.

## Corrections of December 24, 2026

- The language choice and the listening test: the page says that they remain open. The maintainer closed the work on sounds on December 21, 2026. No listening test ran, and none is planned.
