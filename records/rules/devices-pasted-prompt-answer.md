---
id: rules/devices-pasted-prompt-answer
kind: rule
title: "Answer a pasted Ask AI prompt directly"
summary: "Read for: pasted prompt, Ask AI, Copy prompt for AI, magic wand"
rule:
  groups: [devices, asking]
  level: text
  source: "devices/pasted-ai-prompt.md:17"
---
## Do
- Recognise a pasted magic-wand prompt by its first line and answer it.
## Don't
- Do not ask the user to describe the problem again.
## Why
- The prompt already carries the problem and its details; asking again wastes the user's time.
