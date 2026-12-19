---
id: rules/build-own-strategy-fix-step
kind: rule
title: "Tool slip in your own strategy: fix the step"
summary: "Read for: tool not enabled, unknown tool, unimplemented tool, list screen elements"
rule:
  groups: [build, diagnosis]
  level: text
  source: "explain/codes-run-tools.md:22, explain/codes-run-tools.md:26, explain/codes-run-tools.md:27, explain/codes-run-tools.md:28, explain/codes-run-tools.md:29"
---
## Do
- Tool not enabled: allow that tool in the step.
- Screen-element tool refused: change the step to use the screen picture.
- Unknown tool repeating: tighten the instructions.
- Unimplemented tool: change the step to use another way.
## Why
- These come from the step's own instructions or tool set, so the cure is the step (build/7-improve-it).
