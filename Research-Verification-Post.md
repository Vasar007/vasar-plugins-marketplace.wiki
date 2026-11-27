# Research: the verification post

The source is the post ["How the Claude Code team thinks about verification"](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/) by Addy Osmani, dated November 16, 2026. The analysis ran in November 2026. An earlier read of the post left six rows with no candidate, so this run judged those six rows again and added two new rows. One row became a change of `compose-pr`, and one row stays a candidate.

## Summary of the source

The post says that verification loops let one person run many agents at the same time. Flaky tests teach the agent to run a test again, and slow tests make the agent run fewer tests. The post names three kinds of tests that give the most value: end-to-end tests, property tests, and differential tests. A property test uses generated inputs to find edge cases. A differential test gives the same inputs to the old system and to the new system, and the old system gives the right answer. The Claude Code team runs the real app before each commit and keeps the steps in a project skill named `verify`. A new commit gate starts in observe mode. In this mode, the gate only logs the commits that it blocks later in enforce mode. Each commit carries a stamp of its test status, also the value "none". Then the team can find the commits that nobody tested.

## What was useful

### V22: an honest Testing section in compose-pr

- The point: the record of a change says how it was tested, also "none". Then a reader can find the changes that nobody ran.
- The gap: the template of `compose-pr` asks for a "Brief testing approach - 1 sentence". No rule says where the result of a test run comes from. One example says "load tests verify 1000 concurrent orders" with no run behind it. A session that wrote tests but never ran them can then write that the tests pass, and the human reviewer trusts the text.
- The decision: change it. If the input or the session holds the result of a test run, the `## Testing` section names the run. Else it names no run.
- Links: issue [#377](https://github.com/Vasar007/vasar-plugins-marketplace/issues/377) and pull request [#380](https://github.com/Vasar007/vasar-plugins-marketplace/pull/380).

### V7: a smoke run of the real app (candidate)

- The point: run the real app before the commit, and keep the steps in a `verify` skill.
- The gap: the "Trust but verify" rule of `subagent-orchestration` runs only the build and the tests. The template of the project context has no line for a smoke run. A smoke run is a short run of the real program. For example, a CLI fix can pass its unit tests while the new flag is not wired to the parser. Only a run of the CLI shows that.
- The decision: not done now. The analysis judged it useful, with a medium score. But the change needs a base probe with a shell tool, and the machine of the run cannot run one. An earlier probe (issue [#340](https://github.com/Vasar007/vasar-plugins-marketplace/issues/340)) used a project that documents its smoke run, and it found no gap. So V7 stays a candidate until a base probe of a project with no documented smoke run is possible.

## What was not useful

| Id | Point | Reason |
| --- | --- | --- |
| V4 | Prefer end-to-end tests, with a feature map as the rubric. | The scenario tests of `create-tests` already cover the end-to-end kind for the backend. A feature map has no standard file that a skill can read. |
| V5 | Property tests find edge cases that the agent misses. | The change helps only a repository that already has a property library, and a new package is a decision of the user. |
| V6 | Differential tests that run the old and the new system. | The eval rule of the repository is already the differential test for skills, and the test suite is the oracle for a code refactor. |
| V16 | A new gate starts in observe mode, and each commit carries a test stamp. | An observe-mode gate is a hook in the settings of a project, so no skill text can hold it. The stamp part moved to V22. |
| V21 | Tidy test suites, verification steps, and rule files on a routine. | `audit-personal-conventions` prunes stale rules, the review rules report bad tests, and the built-in `schedule` skill runs them on a routine. |
| V23 | Remove the tests that catch nothing. | A later review loop already reports the bad tests that a refactor keeps, so it stays only a small optional add-on. |

## What was done

The change of [#380](https://github.com/Vasar007/vasar-plugins-marketplace/pull/380) adds one writing rule to `compose-pr`. The `## Testing` section names the tests of the diff. If the input or the session shows a test command and its result line, the section names them too. If not, the section writes `Not run in this session.` and claims no pass. The three examples of the skill no longer claim a run. The finish steps of the workflow skills now give the test result to the `pr-composer` agent. So a real run does not turn into "not run".

The proof is an eval run on both sides, 3 runs each:

| Case | Base | Head |
| --- | --- | --- |
| `cmp-pr-untested-diff` (new) | 0.67, the grader `testing-not-run` failed in 3 of 3 runs | 1.00 in 3 of 3 runs |
| `cmp-pr-tested-diff` (guard) | 1.00 | 1.00 |

The guard case gives the same diff with a run result. It makes sure that the rule does not hide a real run. One review round found no Blocker and no High finding. It found one Medium finding and one Low finding, and a second commit fixed both. A test run from before the last code change no longer counts as a result.

Pull request #380 merged on 2026-11-27 with a green CI run, and the run of the merge commit on `main` passed. The change shipped in release [v7.2.2](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.2.2) as dev-essentials 6.1.1.

## Not confirmed

- The analysis has no proof that the built-in `/verify` skill is in every Claude Code version that users have. The docs page on skills lists `/run` and `/verify`, but the skill list of the session of the analysis showed only `run`.
- If the project documents no smoke command, does a base run skip the run of the app? The analysis has no proof. The only evidence is the probe of issue #340, where the project named its smoke run.
- The analysis has no proof that any repository of the maintainer uses a property-test library.
- The analysis has no record of how often `/write-tests` runs on a whole project, or in its refactor mode.
- The post names a feature map but gives no file format for it.
