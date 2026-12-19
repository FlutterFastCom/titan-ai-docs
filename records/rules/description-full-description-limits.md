---
id: rules/description-full-description-limits
kind: rule
title: "Full description missing or too long"
summary: "Read for: full description incomplete, full description too long, 50,000 characters, save refused"
rule:
  groups: [description]
  when: { tools: [update_strategy_metadata], codes: [strategy_full_description_incomplete, strategy_full_description_too_long] }
  level: refuse
  source: "explain/errors.md:62"
---
## Do
- Write the missing English full description, or shorten it to at most 50,000 characters, and save again.
## Why
- The server refuses the save until the full description is present, in English and within the limit.
