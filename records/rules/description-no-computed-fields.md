---
id: rules/description-no-computed-fields
kind: rule
title: "Do not write what Titan computes"
summary: "Read for: phone changes notice, run requirements, metadata fields, what to fill"
rule:
  groups: [description]
  when: { tools: [update_strategy_metadata], codes: [] }
  level: text
  source: "build/4-make-it-live.md:34"
---
## Don't
- Write the phone-changes notice or the run requirements yourself.
## Why
- Titan computes them from the steps, so a hand-written copy can only drift from the truth.
