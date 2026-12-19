---
id: rules/build-reusable-when-called
kind: rule
title: "Set a release reusable when others should call it"
summary: "Read for: reusable, allow calls, set reusable, sub-strategy"
rule:
  groups: [build]
  when: { tools: [set_reusable], codes: [] }
  level: text
  source: "build/4-make-it-live.md:52"
---
## Do
- Call set_reusable on the release when other strategies should be able to call it.
## Why
- Without it, a call to the strategy is refused as not reusable.
