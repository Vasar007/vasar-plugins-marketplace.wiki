# Research on workflow and review skills in two public collections

The study compared two review workflows on December 12, 2026. Keep the current review tools. One report can lose findings between scripts. The other workflow needs an entire ticket system to run its guards.

## What the sources are

- [Alireza Rezvani](https://github.com/alirezarezvani/claude-skills/tree/40b19f35dbeb989f87fae219f700cbc7af635a61) ships `engineering-skills` 2.14.11 and `engineering-advanced-skills` 2.14.27. The separate `workflow-builder` 2.14.5 generates JavaScript. The review formatter belongs to `markdown-html-skills` 2.14.6.
- [Jeffallan](https://github.com/Jeffallan/claude-skills/tree/06f89ecb6b66044e720cc2d8c082546ee1c1e038) ships `fullstack-dev-skills` 0.5.4. The Claude manifest lists 13 commands. The skills folder holds 72 entries. The study selected the six with a workflow domain or review scope.

Both repositories use the [MIT license](https://opensource.org/license/mit). Keep the copyright and permission notices with any copy or substantial portion. The study imported no text or code.

## What was useful

A review needs a link from each finding to the code that supports it. The [review command](https://github.com/Jeffallan/claude-skills/blob/06f89ecb6b66044e720cc2d8c082546ee1c1e038/plugin/commands/spec/review.md#L39-L99) also tells reviewers which tools did not run. It gives each reviewer a separate file. A verifier gets a claim and a location without the name of the reviewer.

In this marketplace, `help-review-pr` reads the linked issue and compares the diff with its requirements. Its review page shows where to read first. In the parallel path, the main agent reads the cited lines again. The two reviewers of `review-loop` in dual mode have separate tasks. The fixer needs evidence before a change.

The [review page command](https://github.com/alirezarezvani/claude-skills/blob/40b19f35dbeb989f87fae219f700cbc7af635a61/markdown-html/commands/cs-md-review.md#L21-L38) calls another skill for the destination and shares two temporary paths. A move needs a test through the caller. Run two reviews in separate folders. With the old package absent, each page must keep its own annotations.

## What did not work

The [C# example](https://github.com/alirezarezvani/claude-skills/blob/40b19f35dbeb989f87fae219f700cbc7af635a61/engineering-team/skills/code-reviewer/expected_outputs/sample_csharp_smells_quality.json#L15-L20) has a score of 45 and 12 entries under `smells`. The [report generator](https://github.com/alirezarezvani/claude-skills/blob/40b19f35dbeb989f87fae219f700cbc7af635a61/engineering-team/skills/code-reviewer/scripts/review_report_generator.py#L91-L166) expects `issues`. With a neutral pull request, the sample contributes no penalty. Two error records also predict 100 and approval. This result follows from a read of the code. No outside code ran.

The [ticket skill](https://github.com/Jeffallan/claude-skills/blob/06f89ecb6b66044e720cc2d8c082546ee1c1e038/plugin/skills/ticket-guard/SKILL.md#L19-L43) needs a session marker, plugin hooks, Git, `uv` and Python. The 23 Python modules of the guard inside the package match the source files byte for byte. Copying one skill folder leaves the runtime behind.

Rezvani lists engineering packages in both catalogs. The root Codex manifest also points to a folder of links. Jeffallan declares the review commands in the Claude package. I found no portable or Codex manifest for that workflow. See the [Claude manifest](https://code.claude.com/docs/en/plugins/manifest-reference) and the [OpenAI package layout](https://developers.openai.com/plugins/build/plugins). Client behavior remains untested.

## State of the candidates

No candidate passed the test for a new change. The comparison found 29 points already present and 38 that need no change. Neither install showed a measured gain. No paid evaluation ran.

If a local review misses a real defect, compare the present tools and the outside skill on the same diff. Keep the model and permissions fixed. Include a clean patch and a missing tool. Count missed defects, false reports, time and context cost before any installation decision.
