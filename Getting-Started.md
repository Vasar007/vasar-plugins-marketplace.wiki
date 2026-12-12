# Getting started

This page takes you from nothing to a first working skill. The file [Installing and updating](https://github.com/Vasar007/vasar-plugins-marketplace/blob/main/docs/installing.md) has the full details.

## Requirements

Choose Codex or Claude Code. The [requirements](https://github.com/Vasar007/vasar-plugins-marketplace#requirements) depend on your task.

- For a pull request review, use Git and a client with access to GitHub.
- For .NET builds and tests, use the .NET SDK. In Codex, install `dev-essentials` before `dotnet-backend-dev`.
- For [[Plugin-kb]], use Bash, Git and a local clone of your knowledge base. The Codex hooks also need Python 3.10 or later.
- For local alerts, see [[Plugin-desktop-sounds]]. The package needs a Windows desktop and a separate setup for each client.

## Start in Codex

Follow [Install in Codex](https://github.com/Vasar007/vasar-plugins-marketplace/blob/main/docs/installing.md#install-in-codex). Install the whole plugin so that its guides and scripts stay together.
Open the repository clone. Try the [Codex example](https://github.com/Vasar007/vasar-plugins-marketplace#try-it) for your first review.
It asks Codex to read the command file and write a local review without comments on GitHub.

## Add the marketplace in Claude Code

Run this command in a Claude Code session:

```text
/plugin marketplace add Vasar007/vasar-plugins-marketplace
```

## Install a plugin in Claude Code

Before installation, read the plugin folder in the repository. Look for scripts and `hooks/hooks.json`.
To see the details first, type the name alone without a menu suggestion.

```text
/plugin install dev-essentials
```

Choose the scope in the details panel. The panel can omit parts of the plugin.
In [Claude Code 2.1.339 or later](https://code.claude.com/docs/en/plugins/install), `/plugin install dev-essentials@vasar-plugins-marketplace` installs for your user account without a confirmation step.

## First use in Claude Code

Each of these first steps is safe. None of them pushes or deletes.

1. With `dev-essentials`, run `/dev-essentials:help-review-pr <pull request URL>` in a clone of the repository of that pull request. Claude writes an HTML review and edits no code. With `--post=all`, it also posts the findings as comments.
2. With `doc-styles`, write "Review this document against the OpenBSD style." Claude reports each difference from the style.
3. With `dotnet-backend-dev`, write "Review this controller against the .NET backend conventions." Claude loads the hub of conventions and compares the controller.
4. With `kb`, run `/kb:setup`. Claude scans the setup, changes nothing, and lists each missing piece. It shows each change and waits for your yes.

## Update the plugins in Claude Code

A push to `main` does not change the plugins that you installed. Only a new `version` in the `plugin.json` of a plugin reaches you, and automatic updates are off by default.

After a new release, use one of these ways:

1. Run `/plugin`, open the "Marketplaces" tab, select `vasar-plugins-marketplace`, and select "Update marketplace".
2. In your shell, run `claude plugin update <plugin>@vasar-plugins-marketplace` for each plugin.

Then run `/reload-plugins` in a running session. For a workflow skill after an update, a new session is the safer choice. See [[FAQ]].

## Safety

Plugins can run hooks and MCP servers on your computer. Read the source before installation.
To enforce limits on Git commands, see the [permission rules](https://github.com/Vasar007/vasar-plugins-marketplace/blob/main/docs/permissions.md).

## Where to go next

- [[Workflows-and-Work-Modes]] explains the gated workflows and the three work modes.
- [[Home]] links to all six plugin guides.
- [[FAQ]] answers the usual problems.
