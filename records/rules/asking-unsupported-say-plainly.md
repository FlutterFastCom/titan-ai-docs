---
id: rules/asking-unsupported-say-plainly
kind: rule
title: "Say plainly when a cause is unsupported"
summary: "Read for: cause unsupported, unknown diagnosis, no classifier, agent diagnostics"
rule:
  groups: [asking, diagnosis]
  when: { tools: [list_agent_diagnostics], codes: [] }
  level: text
  source: "devices/agent-diagnostics.md:60"
---
## Do
- When the cause reads unsupported, say so plainly and do not attempt a fix for it.
## Why
- The current PC Agent has no producer for that cause, so there is nothing specific to fix.
