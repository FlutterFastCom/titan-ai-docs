---
id: rules/description-one-sentence
kind: rule
title: "Write the description as one plain sentence"
summary: "Read for: strategy description, short description, search words, what it delivers"
rule:
  groups: [description, presentation]
  when: { tools: [update_strategy_metadata], codes: [] }
  level: text
  source: "build/4-make-it-live.md:23"
---
## Do
- Write the description as one plain sentence: where it starts, what it delivers, and what the user sees after.
- Use words a user would search with.
## Why
- The description is what users read and search when choosing a strategy.
