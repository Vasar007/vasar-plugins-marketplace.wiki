# Plugin: kb

`kb` wires Claude Code to a personal knowledge base (KB). The KB is a private git repository of Markdown notes. The plugin holds no notes and no hook logic itself. The hook scripts and the procedures stay in the `_claude/` folder of your KB clone. This repository does not hold the KB or these scripts. Without such a clone, the plugin does nothing. Its source is in [`knowledge/kb`](https://github.com/Vasar007/vasar-plugins-marketplace/tree/main/knowledge/kb). The [README of the plugin](https://github.com/Vasar007/vasar-plugins-marketplace/blob/main/knowledge/kb/README.md) is the full reference.

Install it:

```text
/plugin install kb@vasar-plugins-marketplace
```

## What it does

The plugin adds hooks. Each hook calls a launcher script, and the launcher runs the script of the same name from your KB clone:

- `SessionStart`: syncs the KB, then prints the KB root and the index lines.
- `SubagentStart`: gives each subagent the KB root and the core rule.
- `PreToolUse` on `Edit`, `Write`, and `NotebookEdit`: guards note writes.
- `PreToolUse` on `Bash`: approves the KB text checks and read-only git in the KB. It never blocks a call.
- `Stop`: if a file changed, syncs the KB after a turn.
- `SessionEnd`: removes the folder claims of the session.

It also adds these skills:

- `capture`: writes a solved problem, a lesson, or an owner rule into the KB.
- `close-task`: closes the task folder of a merged pull request.
- `setup`: helps you to fix each missing piece on a machine. Claude does not start it by itself. Type `/kb:setup`.

## Requirements

- Bash. On Windows, use Git Bash.
- A local clone of the KB repository. It must hold the file `_claude/RULES.md`.
- The environment variable `KB_DIR` with the full path of that clone. `/kb:setup` writes it into the `env` block of `~/.claude/settings.json`.

If `KB_DIR` is not set, is not a full path, or names a folder with no `_claude/RULES.md`, the hooks find no clone. Then the `SessionStart` hook prints one line, and every other hook exits with code 0. So the session still works.

## Setup

Run `/kb:setup` once on each machine. It changes nothing until you say yes to a shown change.

## Limits

- A session that signs in with a token or an API key does not load synced plugins. So it runs no KB hook.
- Do not run these hooks and the same hooks from `~/.claude/settings.json` on one machine. Each hook then runs twice.

The README lists more limits.
