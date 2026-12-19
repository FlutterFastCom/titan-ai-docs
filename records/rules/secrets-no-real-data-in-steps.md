---
id: rules/secrets-no-real-data-in-steps
kind: rule
title: "Keep real accounts and codes out of steps and texts"
summary: "Read for: writing a step, strategy title, strategy description, real email or phone"
rule:
  groups: [secrets, build]
  when: { tools: [create_prompt_part, create_strategy, update_strategy_metadata], codes: [] }
  level: text
  source: "build/2-ai-steps.md:44"
---
## Do
- Take accounts, emails, phone numbers and codes from an input.
## Don't
- Write a real account, email, phone number or code into a step, title or description.
## Why
- Steps and texts are seen by everyone the strategy is shared with, and a hard-coded value breaks reuse.
