---
id: rules/build-confirm-tool-exists
kind: rule
title: "Confirm each phone tool exists before using it"
summary: "Read for: phone tools, list tools, tool exists, tool set"
rule:
  groups: [build]
  when: { tools: [list_tools, get_tool, create_tool_set], codes: [] }
  level: text
  source: "recipes/index.md:28-29, build/2-ai-steps.md:22"
---
## Do
- Confirm each phone tool exists with list_tools, and read it with get_tool, before using it.
## Don't
- Assume a phone tool exists.
## Why
- The enabled tool list changes; a step built on a missing tool fails at run time.
