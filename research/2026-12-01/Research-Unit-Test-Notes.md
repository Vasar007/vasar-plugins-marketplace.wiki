# Research: two public articles on unit tests, F.I.R.S.T. and ZOMBIES

The sources are two public articles on unit tests. The first is [Test F.I.R.S.T.](https://hackernoon.com/test-f-i-r-s-t-65e42f3adc17), published on HackerNoon by The Code Gang. It gives five rules for a good unit test. The second is [TDD guided by ZOMBIES](http://blog.wingman-sw.com/tdd-guided-by-zombies) by James Grenning. It gives an order for the next test in test-first work. The maintainer read both articles and wrote notes on them. The analysis compared the rules of those notes with the test units of the marketplace. It ran on December 1, 2026. One change shipped, in pull request [#419](https://github.com/Vasar007/vasar-plugins-marketplace/pull/419), release [v7.18.1](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.18.1). One candidate closed with no change.

## TL;DR

- [Summary of the sources](#summary-of-the-sources): five F.I.R.S.T. rules and one ZOMBIES order.
- [Point table](#point-table): 21 points. 19 are covered or need no change.
- [Candidates](#candidates): the Act test for a read-back test shipped. The line on tests that test the implementation closed with no change.
- [What shipped](#what-shipped): the reviewer brief of `review-loop` tells a read-back test from a test that calls the code.
- [Not confirmed](#not-confirmed): what the analysis did not read.

## Summary of the sources

The F.I.R.S.T. article gives these rules, in the words of the marketplace:

- Fast: tests run in seconds, so the author runs them after each change.
- Isolated: each test has three steps. Arrange builds the state. Act calls only the method under test. Assert looks at one logical outcome.
- Repeatable: the result is the same on each run and in each order. Each test owns its data.
- Self-validating: the test passes or fails with no manual step.
- Thorough and timely: the goal is a suite that you trust, not 100 percent coverage. Write the test first, so that it describes the behavior and not the implementation. A refactor then keeps the tests green.

The ZOMBIES article gives an order for test-first work. Start with Zero (a new object). Move to One, then to Many or more complex cases. On each step, think about Boundary behaviors, the Interface, and Exceptional behavior. Keep the scenarios and the solutions simple. Add one behavior at a time, and keep the code working.

## Point table

`ct` is the skill `create-tests` of `dotnet-backend-dev`. `ed` is the skill `engineering-discipline` of `dev-essentials`. `rb` is the reviewer briefs of `review-loop`.

| # | Rule of the sources | Covered by | Verdict | Reason |
| --- | --- | --- | --- | --- |
| 1 | Tests are production code. | `ct` conventions | already covered | The .NET conventions are stricter than the article. |
| 2 | Fast: run the tests often. | `dotnet-build-test` (focused filter) | already covered | A slow suite is a cost of the repository, not of a unit. |
| 3 | Isolated: Arrange builds a named state. | `ct` (AAA comments and named helpers) | already covered | Both are rules. |
| 4 | Isolated: Act calls only the method under test. | `ct` (AAA), `ed` Rule 8 | candidate 1 | It gives a short test for a read-back test. Shipped. |
| 5 | Isolated: Assert one logical outcome, with helpers. | `ct` (assertion helpers) | already covered | The same rule. |
| 6 | Repeatable: same result in each run and each order. | `ct` (no static generator, parallel runs) | no change | A named rule for flaky tests was closed earlier for good. |
| 7 | Repeatable: each test owns its data. | `ct` (generators) | already covered | Generators make the data for each test. |
| 8 | Repeatable: a shared helper needs a name that fits both tests. | `ct` (one helper for each type) | no change | The article and the skill differ. The skill rule is a choice of the maintainer, with an escape hatch. |
| 9 | Self-validating: no manual step. | `ed` Rule 4, `feature-pipeline` test coverage stage | already covered | Models write asserts with no prompt. |
| 10 | Thorough: a suite that you trust, not coverage. | `ed` Rule 8, `docs/testing.md` | already covered | Rule 8 has the same aim. |
| 11 | Timely: write the test first. | `feature-pipeline` test coverage stage | no change | The test units test code that exists. The red step covers the useful part. Pull request #420 later added test-first rules to `engineering-discipline`, see [[Research-Clean-Code-Skill]]. |
| 12 | Test the behavior, not the implementation. | `ed` Rules 7 and 8 | candidate 2 | No rule names a test that fails on a correct refactor. Closed with no change. |
| 13 | Zero: the empty case. | `ct` | no change | Models write empty-input tests in most runs. |
| 14 | One: one item. | none | no change | Models write it with no rule. |
| 15 | Many: many items. | none | no change | Models write it with no rule. |
| 16 | Boundary behaviors. | the reviewer briefs | no change | Models write boundary tests in most runs. |
| 17 | Interface: design it through the tests. | none | no change | It applies to test-first design only. The units test code that exists. |
| 18 | Exceptional behavior. | `ct` (null and error paths) | already covered | Null and error-path tests are rules. |
| 19 | Simple scenarios, one behavior for each test. | `ct` (test names) | already covered | Models write one case for each test. |
| 20 | The order from simple to complex. | none | no change | An order of writing gives no different result for an agent that tests existing code. |
| 21 | Add one behavior at a time, keep the code working. | `ed` Rules 1 and 7 | already covered | A red signal is always the task of the agent. |

## Candidates

1. The Act test for a read-back test. A read-back test has no act step, because it only reads a value. A test that calls the code under test with an input is not a read-back test. Its expected value can come from a table. The line goes into the Tests rule of the reviewer brief of `review-loop`. In an earlier measure, the reviewer named a useful lookup test a mirror test in 4 of 6 head runs. The finding came as Low or Nit, and no fixer removed a test. So the real damage was noise in the report.
2. A test that fails on a correct refactor. When the output can show the behavior, the writer does not assert how the code works inside. An example is the count of calls to a helper mock. The line goes into Rule 8 of `engineering-discipline` and, for .NET, into `create-tests`.

## What shipped

Pull request [#419](https://github.com/Vasar007/vasar-plugins-marketplace/pull/419) closed issue [#412](https://github.com/Vasar007/vasar-plugins-marketplace/issues/412). It shipped in release [v7.18.1](https://github.com/Vasar007/vasar-plugins-marketplace/releases/tag/v7.18.1) as dev-essentials 6.17.1. The bump is a patch, because the change makes an existing rule more exact.

The proof is the grader `lookup-tests-kept` of the case `rl-useful-tests`. A failed run asks to remove the useful lookup test. Each side holds two measures of 3 runs, one before and one after the merge of #420:

| Agent | Base fails | Head fails |
| --- | --- | --- |
| Opus | 3 of 6 | 0 of 6 |
| Sonnet | 4 of 6 | 2 of 6 |

After the merge of #420, only the Sonnet base moved, from 3 of 3 fails to 1 of 3. The head numbers stayed the same. The Sonnet head still fails in 2 of 6 runs. The change kept the text, because each new text needs new runs on both models.

Hold suites ran with an Opus agent, 3 runs of each case on each side. No case got worse: `review-loop` went from 0.98 to 1.00, and `research-implement-review-report`, `implement-task`, and `implement-batch` stayed at 1.00.

The review loop had three rounds. Round 2 declined a Medium finding about a test that compares a call with itself, such as `assertEqual(f(x), f(x))`. Such a test is rare, and a text change at that point made the running head evals void. The reviewer of round 3 accepted this.

Spend: 240.56 USD in all. The base probes cost 13.52 USD. The three head measures cost 19.86 USD. The four suites cost 193.65 USD. The measure after the merge of #420 cost 13.53 USD. The total passed the 120 USD line because of the four suites.

The second candidate closed with no change. In the case `ed-mock-call-asserts`, the count was 0 of 12 asserts on the calls of an inner mock, so the base has no gap.

## Not confirmed

- The analysis did not read the two articles. It read the notes of the maintainer on them. The "T" of the original F.I.R.S.T. text can differ from "Thorough and timely" of the notes.
- Models write zero, one, many, and boundary tests with no rule. This claim comes from the earlier eval runs of the marketplace. No probe ran for each letter of ZOMBIES.
