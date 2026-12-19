---
id: rules/build-reuse-tool-set
kind: rule
title: "Reuse a fitting tool set, else create one and keep its version"
summary: "Read for: tool set, reuse tool set, create tool set, tool set version"
rule:
  groups: [build]
  when: { tools: [list_tool_sets, get_tool_set_version, create_tool_set], codes: [] }
  level: text
  source: "build/2-ai-steps.md:16"
---
## Do
- Reuse an existing tool set when one fits.
- Otherwise create one and keep its returned tool-set version ID.
## Why
- The prompt composition needs that exact version ID, and reuse avoids duplicate sets.
