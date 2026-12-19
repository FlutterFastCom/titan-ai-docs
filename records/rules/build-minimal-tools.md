---
id: rules/build-minimal-tools
kind: rule
title: "Give a step only the tools it needs"
summary: "Read for: tool set size, which tools, step tools"
rule:
  groups: [build]
  when: { tools: [create_tool_set], codes: [] }
  level: text
  source: "build/2-ai-steps.md:24"
---
## Do
- Give each AI step only the tools it needs.
## Why
- Fewer tools mean fewer wrong moves by the run AI.
