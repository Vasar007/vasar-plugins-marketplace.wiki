# Research on agent-sounds for two clients

## Summary

The goal is one alert per event on a chosen Windows desktop. Each client needs its own voice.
Use one action map, a private folder and separate controls for volume and mute. Missing clips must cause no error. Updates must preserve the choices.
The public package must contain no private recordings. Other hosts must stay silent after a sync.

- [Source and rights](#what-the-source-is) describe the release and the two clients.
- [Point table](#point-table) compares the plugin with the desktop requirements.
- [Candidates](#candidates) and [static test](#what-did-not-work) explain why the plugin does not qualify.
- [Open evidence](#not-confirmed) lists the limits of the review.

## What the source is

Jovanni Lo wrote [agent-sounds 1.0.9](https://github.com/lodev09/agent-sounds/tree/bf58f39c2e001228be9ca85a7b2f243cb4327eb3).
The review on 2026-12-12 used commit `bf58f39c2e001228be9ca85a7b2f243cb4327eb3`.
Both plugin manifests and `package.json:3` give the same version.
GitHub lists [v1.0.9](https://github.com/lodev09/agent-sounds/releases/tag/v1.0.9) as the latest release.
Its release commit dates to September 7. The October 5 commit adds a security policy.
The repository remains open. `SECURITY.md:5` limits support to the latest release.
These facts show past upkeep. They give no promise of future fixes.

The [MIT license](https://github.com/lodev09/agent-sounds/blob/bf58f39c2e001228be9ca85a7b2f243cb4327eb3/LICENSE#L3-L21) permits reuse and changes to the software.
Keep `Copyright (c) 2026 Jovanni Lo` and the full license with any copy or substantial part.
[Credits](https://github.com/lodev09/agent-sounds/blob/bf58f39c2e001228be9ca85a7b2f243cb4327eb3/README.md#credits) describe personal use and name the game sources.
The two Warcraft packs credit Blizzard. The other packs credit Supergiant Games and Westwood Studios or EA.
No pack includes a separate grant from the rights holder for public distribution. Exclude all recordings.

The `sounds` skill calls a Bash script to change sources, volume and mute.
The hooks call [play.sh](https://github.com/lodev09/agent-sounds/blob/bf58f39c2e001228be9ca85a7b2f243cb4327eb3/scripts/play.sh) on their own.
The README names the `lodev09/agent-plugins` catalog and an optional npm command.
[Claude Code](https://code.claude.com/docs/en/plugins/manifest-reference#hooks) loads the default hook file.
Without a manifest override, [Codex](https://learn.chatgpt.com/docs/hooks#plugin-bundled-hooks) uses that file. Codex requires trust before the hook runs.
Here `.codex-plugin/plugin.json:1-22` has no override.
Neither declaration proves that the shell commands work on native Windows.

## Point table

The paths below refer to the source unless the row names the marketplace.
`P` means `scripts/play.sh`. `M` means `scripts/agent-sounds.sh`.

| Point | Verdict | Place or reason |
| --- | --- | --- |
| Match plugin versions across clients. | already there | Marketplace `docs/authoring.md:10` and `tests/test_codex_marketplace.py:29-37`. |
| Share one hook file. | no change | `hooks/hooks.json:1-76` lacks a host gate. Marketplace `docs/authoring.md:8-9` separates client tests and hooks. |
| Map approvals and stops to actions. | in the design | `hooks/hooks.json:55-70` uses `done` and `ask`. This design already calls for shared actions. |
| Sound on startup, prompts, subagents and plan changes. | no change | `hooks/hooks.json:3-54` adds calls for routine events. |
| Load unmuted defaults with all packs. | no change | `P:7-19` and `config.json:2-4` allow playback before a local choice. |
| Pool sources across clients. | no change | `P:21-43` picks a random clip without a client key. Both clients can use the same voice. |
| Store preferences outside the package. | in the design | `M:4-12` seeds a user file. This design requires choices to survive updates. |
| Store custom packs in the plugin. | no change | `M:42-45` and `README.md:75-92` look under `sounds/`. A replacement can lose custom files. |
| Skip missing files. | in the design | `P:29-41` filters missing paths. This design already requires quiet failure. |
| Use Windows from WSL or a Linux player. | no change | `P:61-70` can start a player on a host that must stay silent. |
| Start a Windows player from Bash. | no change | `P:12-17,45-53,72-77` needs Python and either FFplay or PowerShell. No proof covers the Windows shell or a missing device. |
| Mute and set volume independently. | in the design | `M:269-289,308-322` keeps separate values for controls that this design requires. |
| Forward skill arguments to the control script. | no change | `skills/sounds/SKILL.md:14-28` adds another interface. Even `status` can create the user file in `M:9-12`. |
| Update both clients from one command. | no change | `M:339-360` calls both available clients. This extends the scope of a local change. |
| Include game recordings in the package. | no change | `package.json:38-47` includes `sounds/`. The credits lack proof of permission to ship the clips. |

## Candidates

[PR 472](https://github.com/Vasar007/vasar-plugins-marketplace/pull/472) added [[Plugin-desktop-sounds]]. It uses one local player with a separate event map and private pack for each client.
A direct install conflicts with the host and voice requirements.
The skill alone still calls the same scripts. A fork needs new registration, voice selection, storage and packaging.
A local adapter can give each client its own pack.
It also leaves one team responsible for both event maps and Windows tests.

## What did not work

A static test compared the four `source.json` files with the Git tree.
The manifests name 31 distinct clips. All 31 paths exist. All 31 audio paths have a mapping.
The same defaults give both clients seven choices for `ask` and ten for `done`.
For example, both clients can select the first `done` entry in `sounds/peon/source.json:12-15`.
One shared pool cannot guarantee a different voice for each client.
On WSL, the Linux branch can also call Windows PowerShell.
These results come from the files. No audio or script ran.

## Not confirmed

The review covered the 25 text files at this commit. It excluded the catalog submodule and all audio data.
No test files appear in the tree. Playback quality, actual client behavior and token cost remain unknown.
A fair test needs identical events, separate profiles and a fake player for each design.
Count calls and pack names on Windows. Require no registrations, downloads or calls on other hosts after sync.
No measured gain justifies an installation.
