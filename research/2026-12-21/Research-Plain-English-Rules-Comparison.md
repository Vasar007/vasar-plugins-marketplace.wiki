# Do plain English rules help the replies?

Own measurement, December 22, 2026. Claude Code 2.1.354 with Opus 5.6.

Two judge models found replies clearer without a strict set of plain English rules. One short sentence that asks for natural plain text worked at least as well. The comparison did not show that the rules make the prose stiff.

## The question

The prompt audit guide in Claude Code 2.1.354 says that a controlled language as a rule for all writing makes text stiffer. [One user](https://x.com/theo/status/2135111257858650139) reported the same without a measurement. The article on Opus 5.6 gives [similar advice](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/) on old writing rules.

The tested setup had such rules in two places. The public plugin `simple-english` adds them with a start hook, and personal instructions repeat a part of them. They limit sentence length, headings, bold text and lists in a reply.

## Method

- Three versions: the current rules, no rules, and one short sentence that asks for natural plain text.
- 12 fixed requests in Russian and English. Eight ask for a chat reply, and four ask for a document.
- Two replies for each request and version, so 72 replies. No tools.
- Two judges: GPT-6.3 Astra and Fable 5.2. Each one read 48 pairs in random order with no version names.
- `/context` proved the isolation before the runs. The setting `claudeMdExcludes` cut the memory files from 9.7k to 20 tokens. The setting `enabledPlugins` removed the text of the hook.

## Result

The numbers count the pairs that each version won. The first number belongs to the current rules.

| Judge and point | Against no rules | Against one sentence |
| --- | --- | --- |
| Astra, overall | 10 to 13, 1 tie | 11 to 11, 2 ties |
| Fable, overall | 6 to 18 | 3 to 21 |
| Astra, clear on one read | 7 to 17 | 3 to 20, 1 tie |
| Fable, clear on one read | 1 to 17, 6 ties | 0 to 20, 4 ties |
| Astra, natural | 8 to 10, 6 ties | 7 to 10, 7 ties |
| Fable, natural | 9 to 11, 4 ties | 10 to 12, 2 ties |

- Clarity gives the strongest result. The reasons of both judges often name headings, labels and lists, which the rules limit.
- The point "natural" is close to even. So the claim about stiff prose has no support here.
- The judges chose the same overall winner in only 25 of 48 pairs. The overall score is weak evidence.
- The replies had almost the same length. The current rules cost about 1,400 more tokens in each session.

## Decision

The recommendation is a scope and not a removal. Keep strict rules for documents that a script tests. For chat and other text, use one sentence. After this comparison, the maintainer replaced the personal rule for all writing with a short request for natural prose. The strict rules stay only for notes that a script tests.

## Limits

The set has 12 requests, no tools and one writer model. The visible format can show a judge which version it reads. No person rated the replies.
The run cost 9.27 USD at list prices: 4.47 for the replies and 4.80 for the Fable judge. The cost of the Astra judge is not included.
