# FAQ

## The update does not arrive. What do I do?

A push to `main` does not change your installed plugins. Only a new `version` in the `plugin.json` of a plugin reaches you. Automatic updates are off by default. Open `/plugin`, go to the "Marketplaces" tab, select `vasar-plugins-marketplace`, and select "Update marketplace". Or run `claude plugin update <plugin>@vasar-plugins-marketplace` in your shell. Then run `/reload-plugins`. See [Installing and updating](https://github.com/Vasar007/vasar-plugins-marketplace/blob/main/docs/installing.md#update-the-plugins).

## The install panel says the plugin stays pending.

The panel runs the reload itself. If the reload invalidates the prompt cache, the panel warns and leaves the plugin pending. Run `/reload-plugins --force`.

## What does `/reload-plugins` do?

It loads the changes of an install or an edit of the configuration into a running session, with no restart. After a plugin update, a new session is safer for the next workflow skill. The docs report that such a session often did not start the skill after `/reload-plugins`. The cause is not known. See [Working across sessions](https://github.com/Vasar007/vasar-plugins-marketplace/blob/main/docs/workflows.md#after-a-plugin-update).

## A skill does not start. Why?

Some skills need you to name them:

- You must name the style of `doc-styles`, for example "OpenBSD style". For a document with no named style, use `create-documentation` of `dev-essentials`.
- You must name `feature-pipeline` to start it.
- You must type `/kb:setup` to start it.

Also read the [requirements](Getting-Started). A missing `python3` makes the hook of `doc-styles` do nothing. After an update, start a new session.

## Does it work on Windows?

The plugins need a POSIX shell for some units. Use Git Bash. The `kb` plugin needs Bash (Git Bash on Windows). The whole unit suite of the repository passes only on Linux. Contributors on Windows use WSL2 with the scripts in `tools/wsl/`. See [[Evals-and-Testing]].

## Why does Claude ask before it pushes or merges?

A skill pushes only after your yes, a push flag such as `--commit-push`, or the full mode. The `merge-pr` skill merges only on your request. A plugin cannot ship permission rules. Add the rules of the [permissions guide](https://github.com/Vasar007/vasar-plugins-marketplace/blob/main/docs/permissions.md) to your own configuration file. They forbid a force push and `--no-verify`, and they can ask before each merge.

## The workflows need GitHub. How do I add it?

The units that read or post pull requests use the `gh` CLI first. Install `gh`, and sign in with `gh auth login`. A GitHub MCP server is an optional second route. In Claude Code, `/plugin install github@claude-plugins-official` adds one.

## Where do the workflows write their notes?

Into a notes folder. A folder that you name wins. Then a folder that the `CLAUDE.md` of the repository names. Then the task folder of a KB clone. Else `~/claude-notes/<repo>/<branch>/`. Claude Code asks before each write outside the working folders. To allow these writes, add the folder with `/add-dir`. See [[Workflows-and-Work-Modes]].

## Can I use `dotnet-backend-dev` in any .NET project?

It is for a .NET backend with Clean Architecture, DDD, and EF Core. Most of its templates assume a private shared framework of guard and wrapper types. See [[Plugin-dotnet-backend-dev]].

## The `kb` hooks do nothing.

Make sure that `KB_DIR` names the full path of your KB clone, and that the clone holds `_claude/RULES.md`. Run `/kb:setup`. A session that signs in with a token or an API key does not load synced plugins. So it runs no KB hook. See [[Plugin-kb]].
