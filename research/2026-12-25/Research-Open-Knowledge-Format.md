# The Open Knowledge Format 0.3

The two sources, both read on December 25, 2026:

- [Google's New Memory Format Makes Old Methods Obsolete!](https://www.youtube.com/watch?v=7uqnh1_Xbqc) by DIY Smart Code, June 28, 2026, 9:11. It describes version 0.1.
- The [specification 0.3](https://github.com/open-knowledge-format/open-knowledge-format/blob/dfef2d1572aba0f9a1b7d305f6cf02836b62cce1/SPEC.md) at commit `dfef2d1` of December 9, 2026, with its README and its two skills. The license is Apache-2.0.

The Open Knowledge Format (OKF) describes a folder of Markdown notes for people and agents. Each note has a short header. Only the field `type` is required. An `index.md` lists the notes of a folder, and a `log.md` lists the changes.

## What changed since October

- The format left Google Cloud. The [old repository](https://github.com/GoogleCloudPlatform/open-knowledge-format) is deprecated since November 18, 2026. The [new home](https://github.com/open-knowledge-format/open-knowledge-format) has its own organization.
- Version 0.3 has two breaking changes. A path without a leading `/` now starts at the folder of its file. If a check is older than the last real change of a note, it does not count.
- A retired note can name its successor in `superseded_by`.
- The repository now ships a validator, a scanner and two skills for Claude Code and Codex.

The second breaking change is the best idea. An agent rewrites a note after a person reviewed it. The person never read the new text, so the review ends there.

## A test on real notes

We ran the validator on a private collection of Markdown notes that never aimed at this format. It found 0 errors. The warnings came from other words for `status`, files with no header, and a missing version number. So a tidy Markdown collection is already close to the format.

We also looked at the changes of the date field in those notes. Only about 5 percent of them changed nothing but search words. So that field already marks real changes. The count does not show how often a rewrite made an old review invalid.

## Decision

No change of the plugins, because they ship no note format. For a note collection of one person, the parts of the format sort like this:

| Point | Verdict | Reason |
| --- | --- | --- |
| One subject for each file, an index for each folder, a log | Already there | Common practice in such collections |
| A source for each claim | Already there | It lets a reader repeat the check |
| Repair broken links and headers | Already there | Readers of the format must accept broken links. A header that is not valid YAML breaks the format. A daily check is better than both |
| A link from an old note to its successor | Already there | The format added it in version 0.3 |
| Separate dates for a change and a review | No change | The collection records no reviews. We found no case of harm and did not measure it. With several authors, look again |
| A fixed date for the next check | No change | An event, such as a new version of a tool, is a better trigger. The format itself forbids invented dates |
| Trust levels in each answer | No change | They pay off with several authors |
| Approved queries with a test of each run | No change | They are for business figures |
| One summary at the time of writing, in place of new thinking for each question | Already there | The purpose of such notes |
| Google products in the samples and tools | No change | The text files work without them |
| Title, scope and license of the collection | No change | They help an agent that has several collections |

If you share notes with other people or tools, look at the format again. If version 1.0 comes out, look again too.

## Limits

- The video names no source for "lower token use" and "faster lookups".
- We did not run the two skills, the sample agent or the viewer. An open [issue](https://github.com/open-knowledge-format/open-knowledge-format/issues/54) reports that the viewer runs unsafe HTML from a note.
- The commits come from two people. The number of real users is not known.
