# Contributing

This page is a short map. The rules are in [`CLAUDE.md`](https://github.com/Vasar007/vasar-plugins-marketplace/blob/main/CLAUDE.md) and in the [Authoring reference](https://github.com/Vasar007/vasar-plugins-marketplace/blob/main/docs/authoring.md). Read them before you change a plugin.

## How a change gets in

1. Make your change on a branch. Follow the folder rules of the authoring reference: each plugin is in `<group>/<plugin>/` with its own `.claude-plugin/plugin.json`.
2. Before you push, from the repository root:
   - Run `claude plugin validate .`, and `claude plugin validate ./<group>/<plugin>` for each plugin that you changed.
   - Run `git add` on each new `.md` file. The linters read only the files that git tracks.
   - Run all tests with `python3 -m unittest discover -s tests -v`.
3. Bump the `version` in the `plugin.json` of each affected plugin, in the same pull request. Only a new version reaches the installed users.
4. Add a CHANGELOG entry. For a release, the script `tools/release.py` puts the release section that you wrote into `CHANGELOG.md`, and writes the new versions into `plugin.json`. See the [maintainer tools](https://github.com/Vasar007/vasar-plugins-marketplace/blob/main/docs/tools.md).
5. Open a pull request.

Report a bug or a change idea in the [issue tracker](https://github.com/Vasar007/vasar-plugins-marketplace/issues).

If a new linter release breaks the lint test, open an issue. Then fix the failure at once in its own pull request.

## Version bump rules

The version is set only in `plugin.json`, never in `marketplace.json`.

- MAJOR: a breaking change, such as a removed or renamed skill, agent, or command.
- MINOR: a new feature in a backward-compatible way, such as a new skill.
- PATCH: a backward-compatible fix, such as a typo or a wording change.

If a plugin has a changed file and no higher version than the base branch, a test fails.

## Repository conventions

- The repository is public and personal. Keep all artifacts generic and stack-neutral. Name no workplace and no internal host.
- Names use `lowercase-kebab-case`.
- A new plugin goes into `.claude-plugin/marketplace.json` and into the table of the README.
- Each plugin has an icon at `assets/icon.png`.
- Write the text in plain English. The linters check it.

## A new skill, agent, or command

A new unit goes through a workflow before it merges: define the job, fit the repo, write the evals first, measure it, optimize it, measure again, review it, and ship it. The section "New and imported units" of `CLAUDE.md` has the steps. See also [[Evals-and-Testing]].

## Official documentation first

For a claim about the Claude Code plugin system, read the official documentation first. Do not guess. See the list of pages in [Installing and updating](https://github.com/Vasar007/vasar-plugins-marketplace/blob/main/docs/installing.md#official-documentation).
