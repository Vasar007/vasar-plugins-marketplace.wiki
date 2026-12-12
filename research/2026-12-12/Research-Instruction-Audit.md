# Which agent instructions earn their place

[Lauren (@poteto), prompt](https://x.com/poteto/status/2128595523787431957), December 3, 2026. Read on December 12, 2026. The posts give no reuse license. Use new wording only.

## What was useful

The [opening post](https://x.com/poteto/status/2128593148456898836) asks whether more instructions actually help.
Keep the code fixed, choose the scoring rule first and hide version labels from the judge.
Separate text loaded at startup from files an agent opened later. A low read count alone cannot show that a rule is safe to remove.

## What did not fit

The example compares three conditions. A narrower change needs a comparison that isolates just that change.
A short run can miss a rare error. Keep approval rules and test automatic controls with both allowed and rejected examples.

## Decision

Keep the existing audit. A short evaluation cannot rule out harm from a rare mistake.
No paid evaluation ran.
