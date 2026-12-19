---
id: rules/build-authoring-disabled
kind: rule
title: "Building refused: an administrator must enable it"
summary: "Read for: strategy authoring disabled, cannot build, not allowed to build, create strategy refused"
rule:
  groups: [build, asking]
  when: { tools: [create_strategy], codes: [strategy_authoring_disabled] }
  level: refuse
  source: "build/index.md:11, tools/strategies.md:12, goals/build-a-strategy.md:95-96, explain/concepts.md:28, explain/errors.md:24"
---
## Do
- Stop and tell the user an administrator has to turn on strategy building.
- Offer to run strategies shared with them meanwhile.
## Don't
- Try to turn strategy building on yourself.
## Why
- The server refuses building for this account; only an administrator can change it.
