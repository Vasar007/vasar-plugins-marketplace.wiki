# How a large marketplace exposes agents and skills to two clients

The source is [wshobson/agents](https://github.com/wshobson/agents/tree/36715e2bc3094d584612ec4cf91d290bfb526ac8) by Seth Hobson. The study used commit `36715e2` of December 12, 2026. The root license and the review package use MIT. A substantial copy must keep the copyright and permission notice. Some entries list other terms. This study proposes no copy.

## What the source is

The [Claude catalog](https://github.com/wshobson/agents/blob/36715e2bc3094d584612ec4cf91d290bfb526ac8/.claude-plugin/marketplace.json) lists 92 local packages and two Git subdirectories. The [Codex catalog](https://github.com/wshobson/agents/blob/36715e2bc3094d584612ec4cf91d290bfb526ac8/.agents/plugins/marketplace.json) lists the 53 local packages with source skills. The other local packages contain agents or commands. The [adapter tests](https://github.com/wshobson/agents/blob/36715e2bc3094d584612ec4cf91d290bfb526ac8/tools/tests/test_adapters.py#L353-L381) show the difference between catalog installation and a separate export.

## What was useful

The [install guide](https://github.com/wshobson/agents/blob/36715e2bc3094d584612ec4cf91d290bfb526ac8/docs/harnesses.md#L111-L122) tells the reader which files each route supplies. Take [agent-teams](https://github.com/wshobson/agents/tree/36715e2bc3094d584612ec4cf91d290bfb526ac8/plugins/agent-teams) version 1.0.4. The Claude Code command `/agent-teams:team-review` assigns a reviewer to each topic. It passes the diff to the reviewer. The Codex manifest points to source skills. The generator separately converts the command into a skill and the reviewer into a TOML file.

The [catalog tests](https://github.com/wshobson/agents/blob/36715e2bc3094d584612ec4cf91d290bfb526ac8/tools/tests/test_catalog_coverage.py#L23-L45) compare documentation with source files. A similar comparison here found that the plugin table and the Codex install names agree. A wrong package path and a wrong install name each broke that comparison.

## What did not fit

The [generator](https://github.com/wshobson/agents/blob/36715e2bc3094d584612ec4cf91d290bfb526ac8/tools/adapters/codex.py#L406-L446) chooses write access for a reviewer whose tool list includes Bash. A change of file format also leaves the team protocol in the instructions. The marketplace can keep its current command files and agent briefs. The [Codex guide](https://github.com/Vasar007/vasar-plugins-marketplace/blob/7d901666ac70ecc26060c3124479aa1d9cded266/essentials/dev-essentials/CODEX.md) describes how to read them.

The source command merges findings by location. Its review skill keeps two different defects on one line. The existing dual review groups findings by defect. No controlled trial shows that adding the outside package improves that result. The study used a static read of the files. It did not install the package or run a model test.

## State of the candidate

[PR 470](https://github.com/Vasar007/vasar-plugins-marketplace/pull/470) added review examples for both clients. The guide explains why the full plugin folder matters.

At the revision under study, the [first steps and requirements](https://github.com/Vasar007/vasar-plugins-marketplace/blob/7d901666ac70ecc26060c3124479aa1d9cded266/README.md#L32-L51) gave a Claude command and said that all plugins needed Claude Code. The same page offered Codex. Label the examples by client and link to the current Codex guide. A reader must be able to find the command file from the first example. Keep the existing Claude command.
