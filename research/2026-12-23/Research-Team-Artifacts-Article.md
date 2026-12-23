# How the Claude Code team uses artifacts

[Article by Kevin Martin](https://claude.com/resources/articles/how-the-claude-code-team-uses-artifacts), December 16, 2026. Read on December 23, 2026.

An artifact is a page that Claude publishes. The article sorts pages by their lifetime. A short-lived page serves one decision or one review. A living page stays in use, so it needs an owner or a routine that updates it, a visible time of the last refresh, and an end.

## What was useful

Before you make a page, ask how long people will use it. For a living page, write down who updates it and which event ends it. An old page with no date looks current. If you discard a page whose layout worked, save the prompt first.

## Decision

Line numbers are from commit [`6eaa32b5`](https://github.com/Vasar007/vasar-plugins-marketplace/tree/6eaa32b5). `S/` is `essentials/dev-essentials/skills/`.

| Point | Verdict | Place or reason |
| --- | --- | --- |
| Lifetime, owner and end of a page | No change | `S/create-html-artifact/SKILL.md:13` covers local files and skips hosted pages. This is a habit of the person who publishes |
| One page for all design decisions | Already there | The skill `decision-interview` |
| A review brief for a batch of changes | Already there | The command `help-review-pr` renders an HTML review |
| A tracker with a change log, and a review queue | No change | GitHub does this job, and nobody asked for more |

## Limits

We read the text, not the pictures.
