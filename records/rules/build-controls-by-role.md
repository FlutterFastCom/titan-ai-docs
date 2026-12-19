---
id: rules/build-controls-by-role
kind: rule
title: "Name a control by its role and place"
summary: "Read for: prompt wording, button label, other language, Cyrillic"
rule:
  groups: [build]
  when: { tools: [create_prompt_part], codes: [] }
  level: text
  source: "build/2-ai-steps.md:42"
---
## Do
- Name a control by its role and place, such as 'the red record button at the bottom'.
- Put text in another script (Cyrillic) only inside quotes.
## Don't
- Name a control only by its quoted label.
## Why
- The user's phone may show another language, so a label alone may not match.
