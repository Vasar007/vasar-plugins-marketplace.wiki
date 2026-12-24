# Research on Spec Kit and planning

On December 12, 2026, the review compared [GitHub Spec Kit](https://github.com/github/spec-kit/tree/425e9b14305d3e19547f36b9371c849c96fe6a74) with the planning tools in `dev-essentials`.
One idea merits a test. Keep the current tools until a comparison shows a gain. (state on 2026-12-24: the test ran, no change).

## What the source is

The December 11 snapshot declares `1.5.1.dev0` in [pyproject.toml](https://github.com/github/spec-kit/blob/425e9b14305d3e19547f36b9371c849c96fe6a74/pyproject.toml).
The [MIT license](https://github.com/github/spec-kit/blob/425e9b14305d3e19547f36b9371c849c96fe6a74/LICENSE) permits reuse with the copyright and permission notices.
Spec Kit writes project principles in a constitution. It separates the feature description, technical plan and task list.
Its [example workflow](https://github.com/github/spec-kit/blob/425e9b14305d3e19547f36b9371c849c96fe6a74/workflows/speckit/workflow.yml#L43-L80) asks for review after the specification and plan. It goes from tasks to implementation without the separate analysis command.

## What was useful

[The analysis command](https://github.com/github/spec-kit/blob/425e9b14305d3e19547f36b9371c849c96fe6a74/templates/commands/analyze.md#L112-L164) asks two questions. Does every requirement that needs work have a task? Does each task serve a requirement or user story?
A plan can agree with the specification and still omit an action.

| Point | Result |
| --- | --- |
| Separate needs from technical choices | The requirements and specification stages of `feature-pipeline` already do this. |
| Connect tests to the plan | [The specification stage](https://github.com/Vasar007/vasar-plugins-marketplace/blob/7d901666ac70ecc26060c3124479aa1d9cded266/essentials/dev-essentials/skills/feature-pipeline/stages/spec.md#L305-L313) already connects criteria, tests and steps. |
| Test whether all work has a reason | [The plan audit](https://github.com/Vasar007/vasar-plugins-marketplace/blob/7d901666ac70ecc26060c3124479aa1d9cded266/essentials/dev-essentials/commands/audit-plan.md#L23-L39) asks about agreement, clarity and order. The reverse comparison merits a test. (state on 2026-12-24: it passed) |
| Track progress | [The implementation command](https://github.com/Vasar007/vasar-plugins-marketplace/blob/7d901666ac70ecc26060c3124479aa1d9cded266/essentials/dev-essentials/commands/implement.md#L61-L74) already marks completed work. |

## A test for the plan audit

A program must write the header even for an empty export. The current program returns early. The plan adds only a test for this case.
The plan also changes the default delimiter without a reason. The reviewer must find both problems and leave the files alone.
Score each defect separately. Accept a specific question about the unsupported change. A second plan fixes both problems. Both plans require a date column in each route. Neither plan needs a separate edit for each route that uses the same column list.

Compare a direct request to match the work with a plain request to audit the folder. Keep the fixture, model and tools the same on each side.
If the current command already finds both problems without false alarms, stop.

## What did not fit

A general review must accept a single file or a folder. The Spec Kit analysis expects three named documents.
The [Claude Code adapter](https://github.com/github/spec-kit/blob/425e9b14305d3e19547f36b9371c849c96fe6a74/docs/integrations/claude.md) and [Codex adapter](https://github.com/github/spec-kit/blob/425e9b14305d3e19547f36b9371c849c96fe6a74/docs/integrations/codex.md) generate project skills.
Direct use adds setup, scripts and project state. The [Python helper](https://github.com/github/spec-kit/blob/425e9b14305d3e19547f36b9371c849c96fe6a74/scripts/python/common.py#L140-L159) can save a folder override even during a document review. (state on 2026-12-24: fixed for the analysis command)
An extension of the existing command can keep its read-only scope without a new dependency.

## Limits

This review covered the core prompts and selected scripts, adapters and test cases. The [field cases](https://github.com/github/spec-kit/blob/425e9b14305d3e19547f36b9371c849c96fe6a74/tests/fixtures/constrained-fields.md) give expected results.
No model comparison or installation ran. (corrected on 2026-12-24, see below) Client behavior, actual context cost and a gain remain unproven.

## Corrections of December 24, 2026

- The test: the page says that one idea merits a test. On December 13, 2026, the current `audit-plan` command found both planted problems in each run, so it stays as it is. See [[Research-Run-Report]], section Plan audits.
- Folder override: at commit `571736d3`, the analysis command no longer saves it ([file](https://github.com/github/spec-kit/blob/571736d3/templates/commands/analyze.md)). Its script runs with `SPECIFY_FEATURE_NO_PERSIST=1`.
- Limits: the page says that no model comparison ran. A model test of `audit-plan` ran after the review. No comparison with Spec Kit and no installation ran.
