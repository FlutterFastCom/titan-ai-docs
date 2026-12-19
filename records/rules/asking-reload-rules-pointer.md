---
id: rules/asking-reload-rules-pointer
kind: rule
title: "Reload the Titan rules when pointed to"
summary: "Read for: rules pointer, Titan rules apply, reload rules, lost context"
rule:
  groups: [asking]
  when: { tools: [load_titan_assistant], codes: [] }
  level: text
  source: "assistant/protocol-core.md:9"
---
## Do
- When a reply says Titan rules apply, call load_titan_assistant to read the rules again before going on.
## Why
- Until the rules are loaded, every other tool answers only with the rules, so nothing else can proceed.
