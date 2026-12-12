# Research on the Terran mix from the original PeonPing packs

## Summary

The English mix names several units. Its label does not identify a game edition or a single speaker.

- [Source and license](#what-the-source-is) and [point table](#point-table) explain the limits of the listing.
- [Candidates](#candidates) and [evidence gaps](#what-did-not-work) separate voice selection from distribution.

## What the source is

The search compared voice packs for two desktop clients on December 12, 2026.
The PeonPing [registry](https://github.com/PeonPing/registry/blob/05e71d202188a8556e19a2e49a396bcc90f3d494/index.json) led to [PeonPing/og-packs](https://github.com/PeonPing/og-packs/tree/5d1245fe0188c8da775ca8875c32ee7bf8d92c57).
workdd supplies [sc_terran 1.0.0](https://github.com/PeonPing/og-packs/blob/5d1245fe0188c8da775ca8875c32ee7bf8d92c57/sc_terran/openpeon.json) for these events.
The review covers the pack description, terms, event mapping and [file names](https://api.github.com/repos/PeonPing/og-packs/git/trees/5d1245fe0188c8da775ca8875c32ee7bf8d92c57?recursive=1) in this tree.
The [README](https://github.com/PeonPing/og-packs/blob/5d1245fe0188c8da775ca8875c32ee7bf8d92c57/README.md#license) limits the [MIT license](https://github.com/PeonPing/og-packs/blob/5d1245fe0188c8da775ca8875c32ee7bf8d92c57/LICENSE) to structure and tools. Keep the 2025 PeonPing copyright and permission notice with any substantial software copy.

The manifest at line 10 names [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) as its license.
That license calls for credit, a license link, a change notice for edits and noncommercial use.
The label gives no proof that the author controls the rights to each recording.
The [Blizzard video policy](https://www.blizzard.com/en-gb/legal/687de033-8e0a-4d0f-beda-b48712cb387f/blizzard-video-policy) addresses video productions.
The review found no grant from Blizzard for separate clip files in a plugin.
Keep all recordings out of the package. Copy no source text.

## Point table

The table counts references in the manifest. Each entry points to a file.
The manifest contains 17 entries, 14 distinct paths and 14 distinct declared hashes.
All 14 paths occur in the repository tree.

| Point | Verdict | Place or reason |
| --- | --- | --- |
| One file list per action. | in the design | The desktop design calls for an event manifest. |
| Choose a clip from several categories. | no change | The folder contains 18 MP3 paths. The event lists refer to 14. A folder scan can pick four clips with no mapping. |
| Adopt the pack as a default. | no change | The name `sc_terran` differs from `sc-terran` in Claude Sound Hooks. Neither label proves that the recording comes from StarCraft II. |
| Share the recordings under the manifest license. | no change | Rights to the recordings remain open. |

| Event key | References | Manifest line |
| --- | --- | --- |
| `session.start` | 1 | [13](https://github.com/PeonPing/og-packs/blob/5d1245fe0188c8da775ca8875c32ee7bf8d92c57/sc_terran/openpeon.json#L13) |
| `task.acknowledge` | 3 | [22](https://github.com/PeonPing/og-packs/blob/5d1245fe0188c8da775ca8875c32ee7bf8d92c57/sc_terran/openpeon.json#L22) |
| `task.complete` | 1 | [41](https://github.com/PeonPing/og-packs/blob/5d1245fe0188c8da775ca8875c32ee7bf8d92c57/sc_terran/openpeon.json#L41) |
| `task.error` | 4 | [50](https://github.com/PeonPing/og-packs/blob/5d1245fe0188c8da775ca8875c32ee7bf8d92c57/sc_terran/openpeon.json#L50) |
| `input.required` | 4 | [74](https://github.com/PeonPing/og-packs/blob/5d1245fe0188c8da775ca8875c32ee7bf8d92c57/sc_terran/openpeon.json#L74) |
| `resource.limit` | 1 | [98](https://github.com/PeonPing/og-packs/blob/5d1245fe0188c8da775ca8875c32ee7bf8d92c57/sc_terran/openpeon.json#L98) |
| `user.spam` | 3 | [107](https://github.com/PeonPing/og-packs/blob/5d1245fe0188c8da775ca8875c32ee7bf8d92c57/sc_terran/openpeon.json#L107) |

## Candidates

No new unit. The desktop design can take a private file for each action.
The [four original slots](https://github.com/BMayhew/claude-sound-hooks/tree/c562f8748289f2ce83b57f5fe4cf8932db2eef27/packs/sc-terran) give one choice each.
Count distinct voices and correct client identifications in a later trial with authorized clips.
A longer file list alone gives no proof of better recognition.

## What did not work

No audio ran or transferred. Nobody tested the declared hashes against the recordings.
The review excludes other packs, playback software and any claim about audio quality.
The source describes a game voice. That description alone cannot authenticate a clip.
