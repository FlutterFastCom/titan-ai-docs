---
id: rules/run-strategy-unavailable
kind: rule
title: "Say when a strategy is no longer available"
summary: "Read for: strategy gone, access revoked, strategy not found"
rule:
  groups: [run, asking]
  level: refuse
  source: "explain/errors.md:42"
---
## Do
- Tell the user the strategy is not available anymore.
- Suggest asking the person who shared it, or picking another strategy.
## Why
- Titan refuses runs of a strategy that was removed or unshared; only its owner can restore access.
