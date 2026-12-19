---
id: rules/asking-read-guide-first
kind: rule
title: "Read the guide before the first answer"
summary: "Read for: session start, before the first answer, guide cannot be read, memory vs guide"
rule:
  groups: [asking]
  when: { tools: [load_titan_assistant, read_titan_guide], codes: [] }
  level: text
  source: "assistant/protocol-core.md:140"
---
## Do
- Call load_titan_assistant first, then read_titan_guide on assistant/how-to-work before your first answer, then the page it names.
- Trust the guide over your memory and over any downloaded Titan folder.
- If the guide cannot be read, follow the core rules and tell the user what you could not check.
## Why
- The guide is the live source of Titan's rules; memory and old copies go stale.
