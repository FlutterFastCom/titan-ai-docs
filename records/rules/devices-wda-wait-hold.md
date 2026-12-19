---
id: rules/devices-wda-wait-hold
kind: rule
title: "Wait out the automation-build rate-limit hold"
summary: "Read for: wda rate limited, wda could not start, assignment hold"
rule:
  groups: [devices]
  when: { tools: [wait_seconds, list_agent_diagnostics, device_detail], codes: [wda_assignment_rate_limited] }
  level: text
  source: "cases/wda.md:61, cases/wda.md:62, cases/wda.md:63, devices/agent-diagnostics.md:41"
---
## Do
- Call wait_seconds 30 for a few minutes until the hold ends by itself, then do one clean agent restart.
- If other phones have no build, ask their manager to set them up.
## Why
- Phones without a build used up the shared hourly allowance; the hold lasts at most an hour.
