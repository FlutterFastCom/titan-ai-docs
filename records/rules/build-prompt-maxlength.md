---
id: rules/build-prompt-maxlength
kind: rule
title: "Ask for a prompt's maxLength when the file has none"
summary: "Read for: import prompts, user prompt, maxLength, answer length"
rule:
  groups: [build]
  when: { tools: [write_resources], codes: [] }
  level: text
  source: "import/prompts.md:12"
---
## Do
- When an imported prompt has no maxLength, ask the user for one and suggest 300.
## Why
- maxLength is required (1-2,000) and sets the longest answer the prompt may produce.
