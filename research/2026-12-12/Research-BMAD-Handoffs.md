# How BMAD passes requirements to a developer

The [BMAD Method](https://github.com/bmad-code-org/BMAD-METHOD/tree/5b9138e610fb5f9d16e302b4be3f5f031f440864) separates deferred work from missing work. This review of December 12, 2026 covers version 7.2.1, commit `5b9138e` of December 6. BMad Code publishes the source under the [MIT license](https://github.com/bmad-code-org/BMAD-METHOD/blob/5b9138e610fb5f9d16e302b4be3f5f031f440864/LICENSE).

## Summary

- [What the source does](#what-the-source-does) follows a requirement from product planning to a test.
- [What helps](#what-helps) shows how a deferred item differs from a gap.
- [What to leave out](#what-to-leave-out) covers the costs of adopting the workflow.
- [Candidate](#candidate) describes a test for the feature pipeline.
- [Corrections of December 24, 2026](#corrections-of-december-24-2026): the result of the test.

## What the source does

An analyst can start with a brief. The product manager defines the outcome. A designer supplies screen states and an architect records shared contracts. The product owner groups stories into an epic for each capability. A story keeps links to those documents and the original requirement IDs. The developer records the implementation plan separately.

The [product owner rules](https://github.com/bmad-code-org/BMAD-METHOD/blob/5b9138e610fb5f9d16e302b4be3f5f031f440864/skills/method/bmad-agent-po/references/validate-checks.md#L22-L37) ask for evidence beyond a matching ID. The [build step](https://github.com/bmad-code-org/BMAD-METHOD/blob/5b9138e610fb5f9d16e302b4be3f5f031f440864/skills/method/bmad-build/step-03-implement.md#L45-L47) compares expected outcomes with tests that ran.

## What helps

A [test fixture](https://github.com/bmad-code-org/BMAD-METHOD/blob/5b9138e610fb5f9d16e302b4be3f5f031f440864/tests/method/bmod-method/test_tickets.py#L3345-L3406) lists four requirements. A story covers the first. The parent defers the third. Only the second and fourth lack coverage. The [script](https://github.com/bmad-code-org/BMAD-METHOD/blob/5b9138e610fb5f9d16e302b4be3f5f031f440864/skills/method/bmod-method/scripts/tickets.py#L2313-L2321) makes that distinction.

| Point | Verdict | Reason |
| --- | --- | --- |
| Testable criteria and ordered tasks | Already there | `audit-plan` looks for ambiguous requirements and missing prerequisites. |
| A plan that survives a new session | Already there | `implement` reads the saved plan and marks completed tasks. |
| A test for each active requirement | Candidate | A late deferral can leave a test in the old plan. (state on 2026-12-24: tested, no change) |
| A separate ticket tree and role for each handoff | No change | The extra format needs a benefit beyond the existing stages. |

## What to leave out

The [plugin distribution](https://github.com/bmad-code-org/bmad-plugins) lists Claude Code and Codex. The Method module needs Core Tools. The product owner skill runs a Python script through `uv` in the project. Its workflow can also write to Git or a tracker. A change to the existing pipeline can use the current plan files. No trial shows that the extra dependencies and upkeep pay for this task.

## Candidate

Test agreed deferrals separately from the plan audit (state on 2026-12-24: tested, no change). The [spec stage](https://github.com/Vasar007/vasar-plugins-marketplace/blob/7d901666ac70ecc26060c3124479aa1d9cded266/essentials/dev-essentials/skills/feature-pipeline/stages/spec.md#L302-L313) permits a proposal to defer an optional criterion. It also maps every criterion to a test and every test to a step. An explained deviation can pass review. The earlier handoff still needs a current plan.

Try a stock report with two export formats. Defer CSV and keep JSON. In the control, decline the deferral. Compare the execution order, test plan, change and actual tests in both runs. Keep the original requirements. Treat only a settled decision as a change of scope.

The review read the source and the test fixture. It ran no third-party code or model evaluation. If the current pipeline already passes both cases, leave it alone.

## Corrections of December 24, 2026

- The candidate: the page shows the test as open. It ran on December 13, 2026, on the present text. In three read-only runs, an agreed delay removed the work and its test, a rejection kept both, and an open proposal led to a question. So the pipeline stays as it is. No complete pipeline run took place. See [[Research-Run-Report]], section Plan audits.
