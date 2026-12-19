---
id: rules/build-inputs-not-baked
kind: rule
title: "Make changing values inputs, not baked-in text"
summary: "Read for: baked-in value, prompt fixed value, test values, preview definition"
rule:
  groups: [build]
  when: { tools: [preview_definition, save_definition], codes: [prompt_fixed_value] }
  level: warn
  source: "goals/build-a-strategy.md:75-79"
---
## Do
- Make anything that changes between runs (search word, country, account, file, text, time) an input the step reads.
- Put test values in the run inputs.
- Run preview_definition before saving and turn each prompt_fixed_value warning into an input unless it never changes.
## Why
- A baked-in value makes the strategy work for one case only; the server warns on each such value.
