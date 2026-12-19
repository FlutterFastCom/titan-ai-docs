---
id: rules/naming-no-mode-test-words
kind: rule
title: "Keep control mode and test words out of titles"
summary: "Read for: strategy title, HID or WDA in name, test copy name, two similar strategies"
rule:
  groups: [naming, presentation]
  when: { tools: [create_strategy, update_strategy_metadata], codes: [] }
  check: { kind: forbiddenWords, field: title, words: ["(HID)", "HID", "WDA", "test", "copy", "v2", "S1 block"] }
  level: text
  source: "build/4-make-it-live.md:20"
---
## Do
- Tell two strategies with the same result apart by their condition.
## Don't
- Put control mode or test words in a title, such as (HID), WDA, test, copy, v2, step numbers or 'S1 block:'.
## Why
- Mode and test words mean nothing to the user and make the library look unfinished.
