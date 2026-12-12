# How to judge code review after a merge

[Mohamed Hegazy, Claude engineering blog](https://claude.dev/blog/our-prs-doubled-every-45-days/), December 8, 2026. Read on December 12, 2026. The article gives no license for reuse. This analysis uses new wording.

## What was useful

[Figure E](https://claude.dev/blog/our-prs-doubled-every-45-days/) reports 4.9 reverts per thousand merges in June and 1.6 in October.
Monthly volume rose from 13,362 to 100,788. The rounded rates imply about 65 and 161 reverts. The rate fell while the estimated count rose.
Count fixes that leave the original change in place too. The graph excludes them.

## What did not fit

The article covers several products and changes to deployment. The figures cannot isolate the effect of approvals.
The marketplace already separates human reading depth from permission to merge. Any change to that boundary needs evidence from its own missed defects.

## Decision

Keep both review stages and the existing merge policy. Measure user impact before changing either.
No paid evaluation ran.
