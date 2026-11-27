# Plugin: doc-styles

`doc-styles` is a writing style for technical documents. Its skill writes and rewrites Markdown docs in the style of the OpenBSD manual pages. After a write, a hook lints each such document. Its source is in [`essentials/doc-styles`](https://github.com/Vasar007/vasar-plugins-marketplace/tree/main/essentials/doc-styles).

Install it:

```text
/plugin install doc-styles@vasar-plugins-marketplace
```

## What it holds

- Skill `openbsd-style-docs`: it writes uppercase sections in a fixed order, a one-line NAME summary, sorted tag lists, and each default as its own sentence. The default output format is Markdown, not roff or mdoc.
- A hook on `Write` and `Edit`. After each write, it lints the document in this style.

You must name the style to start the skill. For a document with no named style, use the skill `create-documentation` of [[Plugin-dev-essentials]]. The skill sets no style for chat replies.

## Typical requests

- "Write the README of this project in OpenBSD style."
- "Review this document against the OpenBSD style."
- "Rewrite this page like a man page."

## Requirements

The hook needs `python3` on `PATH`. Without it, the hook does nothing. The plugin has no dependency on another plugin.

## See also

The [skill file](https://github.com/Vasar007/vasar-plugins-marketplace/blob/main/essentials/doc-styles/skills/openbsd-style-docs/SKILL.md) says how the skill uses the real OpenBSD manual pages as the reference.
