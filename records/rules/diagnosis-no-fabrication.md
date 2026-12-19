---
id: rules/diagnosis-no-fabrication
kind: rule
title: "Never fill in strategy review facts that are unavailable"
summary: "Read for: strategy review, overview unavailable, missing stats, review view"
rule:
  groups: [diagnosis]
  when: { tools: [get_strategy_overview], codes: [] }
  level: text
  source: "tools/strategy-review.md:14"
---
## Do
- Report an unavailable review fact as unavailable.
## Don't
- Fabricate or overlay review facts.
- Read unavailable as a verified zero.
## Why
- Unavailable means Titan could not tell; a zero would be a false claim the user may act on.
