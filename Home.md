# vasar-plugins-marketplace wiki

This is the wiki of [vasar-plugins-marketplace](https://github.com/Vasar007/vasar-plugins-marketplace). The repository is a personal [Claude Code](https://code.claude.com/docs/en/overview) plugin marketplace for developers who use Claude Code every day. A marketplace is a catalog from which you install plugins. A plugin adds skills, agents, commands, and hooks to Claude Code.

This wiki is a guide and a map. The files in the repository are the source of truth. Each page gives the essence and links to the file for the details.

## The plugins

| Plugin | What it does | Wiki page |
| --- | --- | --- |
| `dev-essentials` | Cross-stack workflows to plan, implement, review, and document changes, and to keep git and pull requests in order. | [[Plugin-dev-essentials]] |
| `doc-styles` | Writes and rewrites Markdown docs in the style of the OpenBSD manual pages. You must name the style to start it. | [[Plugin-doc-styles]] |
| `dotnet-backend-dev` | Skills, a command, and an agent for .NET backend services with Clean Architecture, DDD, and EF Core. | [[Plugin-dotnet-backend-dev]] |
| `kb` | Wiring for a personal knowledge base kept in git: hooks, and skills to capture a solved problem and close a task. | [[Plugin-kb]] |
| `meetings` | Prepares a work meeting in the format that you pick, and writes its follow-up from the transcript or your notes. | [[Plugin-meetings]] |

Most plugins are generic. `dotnet-backend-dev` is the exception. It is for a .NET backend, and most of its templates assume a private shared framework of guard and wrapper types.

## Map of the wiki

- [[Getting-Started]]: requirements, install, first use, and updates.
- [[Plugin-dev-essentials]], [[Plugin-doc-styles]], [[Plugin-dotnet-backend-dev]], [[Plugin-kb]], [[Plugin-meetings]]: one page for each plugin.
- [[Workflows-and-Work-Modes]]: the main workflows and the three work modes.
- [[Evals-and-Testing]]: how the repository tests its skills.
- [[Contributing]]: how a change gets in.
- [[FAQ]]: answers to the questions of a new user.
- [[Research]]: the outside sources that the maintainers analyzed for ideas.

## Where the source of truth is

- [README](https://github.com/Vasar007/vasar-plugins-marketplace/blob/main/README.md): install, plugin table, requirements, and safety notes.
- [docs](https://github.com/Vasar007/vasar-plugins-marketplace/tree/main/docs): the guides for install, workflows, permissions, authoring, testing, tools, and evals.
- [CHANGELOG](https://github.com/Vasar007/vasar-plugins-marketplace/blob/main/CHANGELOG.md): the changes of each release.
- [Latest release](https://github.com/Vasar007/vasar-plugins-marketplace/releases/latest) and the [issue tracker](https://github.com/Vasar007/vasar-plugins-marketplace/issues).
