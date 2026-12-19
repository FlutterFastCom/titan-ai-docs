---
id: rules/description-step-card-summary
kind: rule
title: "Fill the blank step-card summary"
summary: "Read for: step card incomplete, step card summary, save step cards, blank summary"
rule:
  groups: [description]
  when: { tools: [set_strategy_step_cards], codes: [strategy_step_card_incomplete] }
  level: refuse
  source: "explain/errors.md:63"
---
## Do
- Write the blank English step-card summary that the issues name, then save the cards again.
## Why
- The server refuses the cards until every named summary is filled.
