# Evals and testing

This page is an overview. The guides in the repository have the commands and the rules: [Testing](https://github.com/Vasar007/vasar-plugins-marketplace/blob/main/docs/testing.md), [Evals](https://github.com/Vasar007/vasar-plugins-marketplace/blob/main/docs/evals.md), and [Eval cases and graders](https://github.com/Vasar007/vasar-plugins-marketplace/blob/main/docs/eval-cases.md).

## Two kinds of tests

The repository tests skills in two ways:

- Unit tests run with Python. They test the scripts of the plugins and the maintainer tools. They also test the lint of the text, the rules inside the units, the manifests and versions, and the eval cases themselves. The tests of the eval cases call no model.
- Eval cases test the behavior of a skill, an agent, or a command. An eval case is a prompt and its graders. A grader is a pass or fail test of a run. Each eval run calls a model on your account, so CI does not run the evals.

## Run the unit tests

From the repository root:

```bash
python3 -m unittest discover -s tests -v
```

The whole suite passes only on Linux. On Windows, run it in WSL2 with the scripts in `tools/wsl/`. The testing guide lists the tools that some tests need, such as Node.js, Bash, and the .NET SDK.

CI runs the suite on each pull request and on each push to `main`. A second job runs the tests of the plugin scripts and the maintainer tools on Windows. A test run with no passed test fails. The summary of the job shows how the pull request changes the size of the skill texts.

Each test must be able to fail for a bug or a bad change. The section "Useful tests" of the testing guide explains this rule.

## Eval cases

- Trigger cases test that the right unit starts for its words. A near-miss case tests that a unit does not start for the words of a neighbor unit.
- Behavior suites run a workflow skill on a small planted repository. The graders test the files, the commits, the pushes, and the final message.
- Probes test the run environment.

The cases are in the `evals/` folder of their plugin. To compare two commits, use `tests/evals/compare_versions.py`. The evals guide says how, including the runs for plugins with dependencies and the setup of WSL2.

## When a new unit comes in

A new skill, agent, or command needs trigger cases. If it changes files or runs a workflow, it needs behavior cases too. The maintainers record a baseline with the unit and one without it. If the unit does not beat the run without it, the maintainers fix the unit or drop it. See [[Contributing]].

Related: [[Workflows-and-Work-Modes]].
