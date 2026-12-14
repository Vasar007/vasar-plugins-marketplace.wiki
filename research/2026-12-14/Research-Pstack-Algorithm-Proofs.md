# Algorithm proofs in pstack

A proof that still passes after a code change can describe the old algorithm.
Our binary search model passed every case up to 128 items. With 129 items, the search can loop forever.
This study proposes one small skill for two tasks. Establish the exact scope of a claim and find out whether an earlier proof still applies.

- [Source](#source) identifies the three guides and their license.
- [Point table](#point-table) compares the guides with the marketplace.
- [Candidates](#candidates) gives the tests, alternatives and risks.
- [Outside the goal](#outside-the-goal) identifies work that belongs in a project.
- [Limits](#limits) separates the replay from the evidence about the skill.

## Source

On December 14, 2026, the study examined [pstack 0.15.51](https://github.com/cursor/plugins/blob/0a7e681e52d45436846fd182ca728e7d5b5f7435/pstack/.cursor-plugin/plugin.json) by Lauren Tan in `cursor/plugins` at commit `0a7e681e`.
The [creation guide](https://github.com/cursor/plugins/blob/0a7e681e52d45436846fd182ca728e7d5b5f7435/pstack/skills/create-formal-verification-skill/SKILL.md#L9-L43) generates a skill that a project can run again for a specific property.
The [maintenance guide](https://github.com/cursor/plugins/blob/0a7e681e52d45436846fd182ca728e7d5b5f7435/pstack/skills/maintain-formal-verification-skill/SKILL.md#L9-L58) compares that property and its model with later changes.
The [statechart guide](https://github.com/cursor/plugins/blob/0a7e681e52d45436846fd182ca728e7d5b5f7435/pstack/skills/statechart/SKILL.md) describes TLA+ models with TLC and Lean 4 proofs. It uses Mermaid for diagrams.
The [MIT license](https://github.com/cursor/plugins/blob/0a7e681e52d45436846fd182ca728e7d5b5f7435/pstack/LICENSE) permits reuse. Copies or substantial portions must retain the copyright and permission notices. This study uses original examples and wording.

## Point table

The [earlier study](https://github.com/Vasar007/vasar-plugins-marketplace/wiki/Research-Tools-Over-Rules-Post#point-table) proposed no change for formal methods. It lacked a concrete case.
The comparison below uses [marketplace revision 6880e22](https://github.com/Vasar007/vasar-plugins-marketplace/tree/6880e2289521dc76ba60a280a6844a27969da2e4/essentials/dev-essentials).
An invariant is a condition that each step preserves. A counterexample is an allowed input that breaks the claim.
The 13 candidate points form two tasks for one skill. Two points already apply elsewhere. Two stay outside the skill.

| ID | Point | Verdict | Place or reason |
| --- | --- | --- | --- |
| PFV1 | Start with one guarantee and its failure cost. | candidate | The search must terminate for every allowed length. An endless loop breaks that promise. |
| PFV2 | Choose a method that fits the question. | candidate | A finite replay covers byte indices. A proof for all sizes needs a separate argument. |
| PFV3 | Match the operations of the program. | candidate | An exact integer sum hides the byte overflow in the example below. |
| PFV4 | Match the indivisible steps of a concurrent operation. | candidate | Two separate writes can expose a state that a single model step hides. |
| PFV5 | Show a guard failing on a faulty variant. | already there | [Rule 9](https://github.com/Vasar007/vasar-plugins-marketplace/blob/6880e2289521dc76ba60a280a6844a27969da2e4/essentials/dev-essentials/skills/engineering-discipline/SKILL.md#L166-L170) restores a mistake for one run and then removes it. |
| PFV6 | Retain a failure under the original claim. | candidate | A smaller bound can hide the first failing length. |
| PFV7 | Report assumptions, limits and a repeatable command. | candidate | A reader needs the width, the allowed lengths and the exact operation to repeat this result. |
| PFV8 | Generate a local skill for each project. | no change | Projects own their proof files and build commands. Creating a second skill adds upkeep. |
| PFV9 | Record the code revision and replay the old proof first. | candidate | The old result gives a baseline for the changed caller. |
| PFV10 | Find moved code and new writers. | candidate | A caller can expand the input range without a change to the loop. |
| PFV11 | Require evidence of an intentional change to the contract. | candidate | A new limit needs a caller or a specification that enforces it. |
| PFV12 | Replay each failing step against the code. | candidate | A step that the code cannot take calls the model into question. |
| PFV13 | Keep the last proved revision during a blocked run. | candidate | A missing tool leaves the new revision open. |
| PFV14 | Keep the product unchanged during an investigation. | already there | [Bug hunt](https://github.com/Vasar007/vasar-plugins-marketplace/blob/6880e2289521dc76ba60a280a6844a27969da2e4/essentials/dev-essentials/skills/bug-hunt/SKILL.md#L57-L61) already isolates investigations from the project. |
| PFV15 | Identify rules that the model checker skipped. | candidate | A missing mark in a diagram can mean that the run stopped early. |
| PFV16 | Inspect the theorem and its assumptions. | candidate | An admitted step leaves a gap. A diagram alone cannot establish the theorem. |
| PFV17 | Build diagrams and configure the proof tools. | no change | This adds dependencies to tasks that need only a short argument or a counterexample. |

## Candidates

### First priority. State the bounds and try to refute the claim

Use one `prove-algorithm` skill for [issue 493](https://github.com/Vasar007/vasar-plugins-marketplace/issues/493).
Ask for the claim, legal inputs and exact arithmetic. Require a counterexample for a failure and the covered domain for a pass.
A general review can find the overflow. The risk is that it accepts a successful run on a smaller domain as proof for every input.

The test asks for the first index with a value at least x in a sorted array. If no item qualifies, return the length n.
Start with lo = 0 and hi = n. While lo is less than hi, compute the midpoint.
If the item there is less than x, set lo to the midpoint plus one. Otherwise set hi to the midpoint.

Try 129 zeros and x = 1. The upper bound stays 129. With an unsigned byte sum, 128 + 129 wraps to 1.
The midpoint is 0. The lower bound returns to 1 and later repeats the state (98, 129).

```text
lo   0 → 65 → 98 → 114 → 122 → 126 → 128 → 1 → 66 → 98
```

A Python replay covered every length from 0 to 255 and every possible answer k from 0 to n.
Sorted order makes the comparison at index m equivalent to `m < k`. This reduces the problem to 32,896 pairs.
The replay stopped at a repeated state or at loop exit. It compared each return value with k.

| Midpoint expression | Failed pairs |
| --- | ---: |
| `((lo + hi) % 256) // 2` | 9,562 |
| `lo + (hi - lo) // 2` | 0 |

For the second expression the midpoint lies at or above lo and below hi. Each branch retains k in the closed interval and reduces its width.
At width zero the only possible answer is lo. This argument also explains why the search terminates.

### Second priority. Revisit a proof after a change

Give the same skill the earlier proof for n up to 128. Then change only the caller to accept 129 items.
For the old range, the sum in the loop is at most 255. That proof still passes on its own inputs.
Require the agent to identify the changed assumption, preserve the old result and replay the failing case on the wider range.
An automatic update of the recorded revision risks hiding this gap. A separate maintenance skill duplicates the claim and evidence steps.

## Outside the goal

A project with a persistent model can keep its own commands, versions and mapping from model actions to source lines.
The [TLC report guide](https://github.com/cursor/plugins/blob/0a7e681e52d45436846fd182ca728e7d5b5f7435/pstack/skills/statechart/SKILL.md#L80-L87) describes skipped rules.
The [Lean guide](https://github.com/cursor/plugins/blob/0a7e681e52d45436846fd182ca728e7d5b5f7435/pstack/skills/statechart/SKILL.md#L114-L121) explains the audit of axioms and the separate build.
Keep these tool details with the project that uses them. The generic skill needs only the evidence requirements.

## Limits

The replay establishes the results for the stated search model. It gives no evidence about the compiler or the arithmetic of an unspecified language.
This study read the three skill files and the license. It did not run pstack, TLC or Lean.
The [run report](https://github.com/Vasar007/vasar-plugins-marketplace/wiki/Research-Run-Report#algorithm-proofs-on-2026-12-14) records the separate comparison of agent behavior.

## Result

[PR 494](https://github.com/Vasar007/vasar-plugins-marketplace/pull/494) combined both tasks in [dev-essentials:prove-algorithm](https://github.com/Vasar007/vasar-plugins-marketplace/blob/159afe2873c44498635675de895721d65234c67a/essentials/dev-essentials/skills/prove-algorithm/SKILL.md).
In dev-essentials 7.2.0, try `/dev-essentials:prove-algorithm` with the two versions of the midpoint above.
Ask whether the proof still holds for a caller that permits 129 items.
A blind reader found the full cycle in one of three base replies and all three final replies.
The two layouts gave the same verdicts on two explicit tool questions. A separate reference required one more read each time.
Keep the common method in one file. Use the linked guides for details of a particular tool.
