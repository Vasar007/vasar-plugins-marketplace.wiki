# Getting started

This page takes you from nothing to a first working skill. The file [Installing and updating](https://github.com/Vasar007/vasar-plugins-marketplace/blob/main/docs/installing.md) has the full details.

## Requirements

All plugins need Claude Code. Some plugins need more:

- `dev-essentials`: the units that read or post pull requests call the GitHub MCP server (the tools `mcp__plugin_github_github__*`). The `github` plugin of the official marketplace adds it. Some units run Python 3 scripts, for example `bug-hunt`, `review-loop`, and `merge-worktree-projects`. They need a POSIX shell and Python 3 (Git Bash on Windows). Some units use git.
- `doc-styles`: the hook needs `python3` on `PATH`. Without it, the hook does nothing.
- `dotnet-backend-dev`: the .NET SDK, and the plugin `dev-essentials`. Claude Code installs `dev-essentials` with it.
- `kb`: Bash (Git Bash on Windows), git, and a local clone of a knowledge base. See [[Plugin-kb]].

## Add the marketplace

Run this command in a Claude Code session:

```text
/plugin marketplace add Vasar007/vasar-plugins-marketplace
```

## Install a plugin

Install a plugin by name:

```text
/plugin install dev-essentials@vasar-plugins-marketplace
```

In a session, this command opens the details of the plugin in the `/plugin` panel. Read what the plugin adds, then choose a scope: your user, the project, or only your local copy of the project. If the panel warns that the plugin stays pending, run `/reload-plugins --force`.

To install another plugin, use its name in the same command. In your shell, `claude plugin install <plugin>@vasar-plugins-marketplace` installs at user scope. The installing guide also shows how to enable plugins for a project in `.claude/settings.local.json`.

## First use

Each of these first steps is safe. None of them pushes or deletes.

1. With `dev-essentials`, run `/dev-essentials:help-review-pr <pull request URL>` in a clone of the repository of that pull request. Claude writes an HTML review and edits no code. With `--post=all`, it also posts the findings as comments.
2. With `doc-styles`, write "Review this document against the OpenBSD style." Claude reports each difference from the style.
3. With `dotnet-backend-dev`, write "Review this controller against the .NET backend conventions." Claude loads the hub of conventions and compares the controller.
4. With `kb`, run `/kb:setup`. Claude scans the setup, changes nothing, and lists each missing piece. It shows each change and waits for your yes.

## Update the plugins

A push to `main` does not change the plugins that you installed. Only a new `version` in the `plugin.json` of a plugin reaches you, and automatic updates are off by default.

After a new release, use one of these ways:

1. Run `/plugin`, open the "Marketplaces" tab, select `vasar-plugins-marketplace`, and select "Update marketplace".
2. In your shell, run `claude plugin update <plugin>@vasar-plugins-marketplace` for each plugin.

Then run `/reload-plugins` in a running session. For a workflow skill after an update, a new session is the safer choice. See [[FAQ]].

## Safety

A plugin can run hooks and MCP servers on your computer, so read what a plugin adds before you install it. Some skills push, and some say never to force-push or to pass `--no-verify`. These rules are only text. To enforce them, add the rules of [Rules for push, force push, and --no-verify](https://github.com/Vasar007/vasar-plugins-marketplace/blob/main/docs/permissions.md) to your own configuration file.

## Where to go next

- [[Workflows-and-Work-Modes]] explains the gated workflows and the three work modes.
- The page of your plugin: [[Plugin-dev-essentials]], [[Plugin-doc-styles]], [[Plugin-dotnet-backend-dev]], or [[Plugin-kb]].
- [[FAQ]] answers the usual problems.
