# Plugin: kb

The [kb plugin](https://github.com/Vasar007/vasar-plugins-marketplace/tree/main/knowledge/kb) connects Claude Code and Codex to a personal knowledge base (KB).
The KB is a private Git repository of Markdown notes. Its rules and checks stay in its own `_claude/` folder.
The plugin contains no notes. See the [plugin README](https://github.com/Vasar007/vasar-plugins-marketplace/blob/main/knowledge/kb/README.md) for the full setup.

## Codex

Follow [Install in Codex](https://github.com/Vasar007/vasar-plugins-marketplace/blob/main/docs/installing.md#install-in-codex). Use Python 3.10 or later.
On Windows, use Git for Windows and the `python` command. On Linux, use Bash and `python3`.
Set `KB_DIR` to the absolute path of a trusted clone. Alternatively, put that path in `~/.codex/kb-root`.
The environment takes precedence. Review the commands in `/hooks` before use and after each change.

- At session start, the bridge gives the session and its workers the KB root and rules.
- Before a patch, it asks the KB to inspect each path. After a patch, it checks the remaining Markdown files.
- Before shell commands, it checks for Git writes in the main KB clone. It grants no permissions.
- At session end, it releases the claims of the session. Keep your usual sync job.

On Windows, [version 0.7.1](https://github.com/Vasar007/vasar-plugins-marketplace/pull/475) starts its direct guard processes without a console window.
A program that starts another process controls that next window.
Shell scripts and MCP writes can change files without a patch event. Keep file permissions in place.

## Claude Code

After you add the marketplace, run this command in Claude Code.

```text
/plugin install kb@vasar-plugins-marketplace
```

## What it does

In Claude Code the plugin calls scripts from your KB clone for these events.

- `SessionStart`: syncs the KB, then prints the KB root and the index lines.
- `SubagentStart`: gives each subagent the KB root and the core rule.
- `PreToolUse` on `Edit`, `Write`, and `NotebookEdit`: guards note writes.
- Before Bash and PowerShell calls, the KB can block Git writes in its main clone. Bash also supports the approved read commands.
- After Edit and Write, the KB runs the text checks on the edited note.
- `Stop`: if a file changed, syncs the KB after a turn.
- `SessionEnd`: removes the folder claims of the session.

It also adds these skills:

- `capture`: writes a solved problem, a lesson, or an owner rule into the KB.
- `close-task`: closes the task folder of a merged pull request.
- `setup`: helps you to fix each missing piece on a machine. Claude does not start it by itself. Type `/kb:setup`.

## Requirements

Claude Code needs these items.

- Bash. On Windows, use Git Bash.
- A local clone of the KB repository. It must hold the file `_claude/RULES.md`.
- The environment variable `KB_DIR` with the full path of that clone. `/kb:setup` writes it into the `env` block of `~/.claude/settings.json`.

If the path is missing or invalid, the Claude Code launcher cannot find the clone. The start hook prints a message. The other hooks exit without an error.

## Setup

Run `/kb:setup` once on each machine. It changes nothing until you say yes to a shown change.

## Limits

- A session that signs in with a token or an API key does not load synced plugins. So it runs no KB hook.
- Do not run these hooks and the same hooks from `~/.claude/settings.json` on one machine. Each hook then runs twice.

The README lists more limits.
