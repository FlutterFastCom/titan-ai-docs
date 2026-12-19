---
id: rules/diagnosis-diag-unavailable-wait-reread
kind: rule
title: "Agent diagnostics unavailable is a refusal, not an empty list"
summary: "Read for: agent_diagnostics_unavailable, 503, diagnostics empty, Retry-After"
rule:
  groups: [diagnosis, devices]
  when: { tools: [list_agent_diagnostics, wait_seconds], codes: [agent_diagnostics_unavailable] }
  level: refuse
  source: "devices/agent-diagnostics.md:23"
---
## Do
- On HTTP 503 agent_diagnostics_unavailable wait one second and read again.
## Don't
- Treat it as an empty list.
## Why
- The read was refused for a moment; reading it as 'no problems reported' hides real diagnostics.
