# Research: the video on the home repo

The source is the video ["The Home Repo: The effortless multi-repo agent setup"](https://www.youtube.com/watch?v=hWe-j78vNpc) by Matt Pocock, uploaded on November 12, 2026. The analysis ran in November 2026 and judged each point of the video against the plugins of this marketplace, mostly `kb` and `dev-essentials`. No point became a candidate. The video describes a problem that the marketplace and the `kb` plugin already solve in another way.

## Summary of the source

A team has many repositories. If each repository holds its own copy of the skills, the instructions file, and the tools, the copies fall out of sync. If each user keeps them in the user folder, nobody sees them, and they fall behind the team setup. The video proposes a home repo. It is one repository with the private skills, the instructions file, a versioned configuration file, a wiki, and custom tools. Every agent session starts in the home repo. The instructions file lists the path of each code repository. If a repository is missing on a machine, the agent clones it, and parallel agents use a worktree. For many repositories, the list groups them, for example front end and back end. The author prefers a monorepo where it is possible. The home repo also holds a personal wiki of Markdown notes and a CLI that connects to mail, chat, video, and calendar services.

## What was useful

No point became a candidate. Three points confirm the current design:

- HR1 and HR2: copies of skills in many repositories fall out of sync, and a setup in the user folder falls behind. A plugin of this marketplace is one source of each skill. It has a version, and an update replaces the cached copy in every repository.
- HR10: a personal wiki of Markdown notes. The `kb` plugin wires each session to one private repository of notes for all projects.

The main difference is the direction. The home repo starts each session in the notes repository and reaches the code by path. The `kb` plugin starts the session in the code repository, and its hooks bring the notes repository in. The notes folder of `dev-essentials` belongs to the branch of the task, so this direction keeps the notes, the worktree, and the branch together.

## What was not useful

| Id | Point | Reason |
| --- | --- | --- |
| HR3 | Start every session in one home repo, and reach the code by path. | The `kb` plugin gives the same context in the other direction. The notes folder and the worktree rules need the branch of the code repository as the current branch. |
| HR4 | Private skills in the home repo load in every session. | The marketplace is public by rule. Private rules of the owner already live in the notes repository, and the user instructions file imports them. |
| HR5 | A versioned configuration file in the home repo spreads one configuration to the team. | A project configuration file applies only to sessions in that project. `/kb:setup` already writes the user configuration on each machine after a yes. |
| HR6 | The instructions file lists the path of each main repository. | The index of the notes repository names each project, and the start hook prints the index lines. A list of other repositories is data of one user, not a rule of the repository. |
| HR7 | Clone a missing repository, and use a worktree for parallel agents. | `git-worktree-management` already makes one folder for each branch, also for another repository. An automatic clone needs a list of repositories that the marketplace does not own. |
| HR8 | Group a long list of repositories for progressive disclosure. | The structure of the index is data of the notes repository, not text of the marketplace. |
| HR9 | Use a monorepo where you can. | It is a choice of an organization, and no unit decides the layout of repositories. |
| HR11 | Custom CLI tools for mail, chat, and calendar services. | Such tools are personal integrations or MCP servers. The marketplace stays generic. |
| HR12 | One session crosses repositories and uses a skill of another repository. | A workflow run has one repository and one branch, and a change in two repositories is two runs. A plugin skill loads in every repository. `promote-conventions` has its own cross-repo flow with a gate for each repository. |
| HR13 | A setup prompt moves files into a home repo. | `/kb:setup` already finds each missing piece on a machine. The article with the prompt was not read. |

## What was done

Nothing. The analysis found no candidate, so no issue and no pull request came from this source.

## Not confirmed

- The analysis did not read the article "The Home Repo Pattern" and its setup prompt (HR13).
- The analysis did not read the plugin docs on whether a plugin can ship a configuration to its users (HR5).
- The captions name some folders with likely recognition errors. The frames of the tour of the home repo were not viewed, because no verdict depends on them.
