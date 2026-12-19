---
id: rules/diagnosis-diag-no-clock-compare
kind: rule
title: "Do not compare Titan's clock with the agent's clock"
summary: "Read for: diagnostics times, firstReceivedAt, lastAdvancedAt, clock difference"
rule:
  groups: [diagnosis, devices]
  when: { tools: [list_agent_diagnostics], codes: [] }
  level: text
  source: "devices/agent-diagnostics.md:28"
---
## Don't
- Compare Titan's clock fields (firstReceivedAt, lastAdvancedAt) with the agent's first or last observed times.
## Why
- They come from two different clocks; the gap between them says nothing about the problem.
