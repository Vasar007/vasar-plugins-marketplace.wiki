# Research on testing interactive guides with webapp-testing

## Summary

- [Source](#source) reviews a test helper. [Points](#points) separate visual evidence from proof of behavior.
- [Candidates](#candidates) recommends a local comparison before any install.
- [Corrections of December 24, 2026](#corrections-of-december-24-2026): the result of the comparison.
- [Limits](#limits) and [related material](#related) cover what remains unknown.

## Source

On December 12, 2026, the study read [webapp-testing](https://github.com/anthropics/skills/tree/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/webapp-testing) by Anthropic at `c82f95bc9d46711013adb11f692bcd915f559ce0`.
The folder holds an entry, three examples and a server helper. The sixth file is the [Apache 2.0 license](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/webapp-testing/LICENSE.txt).
For redistribution, include the license. Keep relevant notices and any applicable NOTICE attribution. Mark changes under section 4. No copy is proposed.
The examples depend on Python, Playwright and a browser. The helper also starts local processes.
H means `essentials/dev-essentials/skills/create-html-artifact/SKILL.md` at `7d90166`. S means the upstream entry.

## Points

| Point | Verdict | Place or reason |
| --- | --- | --- |
| S19–32 selects a local file or a running app. | already there | H9–17 selects a local file for reports. |
| S35–62 starts one or more services. | no change | Opening a self-contained guide needs none. |
| `scripts/with_server.py:23–32,63–88` runs shell commands and tests a port. | no change | Shell access adds risk. A listening port cannot prove the desired screen is ready. |
| The helper at lines 91–102 stops the processes it holds. | no change | No need to start them. Descendant cleanup remains unproven. |
| S65–89 inspects rendered controls and uses selectors. | candidate | H68–76 leaves browser testing to the reader. (state on 2026-12-24: tested, shipped for guides only) |
| `examples/element_discovery.py:13–38` lists links, buttons and inputs. | no change | An inventory cannot show a broken transition. Avoid logging page content. |
| `examples/static_html_automation.py:13–31` takes images around form actions. | candidate | The test adds observations after a real interaction. |
| `examples/console_logging.py:13–32` captures the console before navigation. | candidate | The test needs an error signal before the first action. Keep sensitive data out of logs. |
| S78–81 treats network silence as readiness. | no change | Use the expected state of each control. A timer can still run on an idle network. |

## Candidates

### Test the state after input

Start with the current HTML author (state on 2026-12-24: the comparison ran). Test playback and form behavior separately.
Give each arm the same local page, viewport, model, input and permission set.
Use “Test the two controls after a pause” and “Make sure that this lesson works offline.”
One timer alters two diagrams. Another keeps ticking on pause but ends on the right frame.
A correct control must pass. Read both captions on every transition and after a wait. Record early script errors.
A screenshot of the first frame misses both defects.

If the author misses a defect, try a short local test at H76. A trial of the outside skill needs a separate setup.
A separate new skill duplicates the task of the author. A fork adds upkeep for browser versions and process handling.
The entry has 96 lines. Measure actual tokens, runtime and unwanted tool calls. Require fewer missed defects with no extra disclosures.
Keep this as part of the guide trial. Run the existing author and review report cases on both sides.
If no renderer can display the page, the result stays open.

## Limits

The [Claude Code guide](https://code.claude.com/docs/en/skills) and [Codex guide](https://developers.openai.com/codex/skills/) describe skill directories.
The upstream entry does not prove that either client can launch that browser here.
The review read code only. It measured no model gain and ran no upstream program. Use a disposable profile for any later authorized trial.

## Corrections of December 24, 2026

- The comparison: the page shows it as open. It ran on December 13, 2026, with the existing HTML author. Nine of 12 pages passed the browser tests. One guide ran past the screen edge. One player kept running after a click on Back. One result was unclear.
- The outcome: [pull request #485](https://github.com/Vasar007/vasar-plugins-marketplace/pull/485) gave [release 8.2.0](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v8.2.0) tests of the saved page for illustrated guides. Other pages got no such step, and the outside skill was not installed. See [[Research-Run-Report]].

## Related

The [current author](https://github.com/Vasar007/vasar-plugins-marketplace/blob/7d901666ac70ecc26060c3124479aa1d9cded266/essentials/dev-essentials/skills/create-html-artifact/SKILL.md#L66-L76) defines the baseline.
