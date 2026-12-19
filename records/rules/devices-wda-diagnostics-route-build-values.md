---
id: rules/devices-wda-diagnostics-route-build-values
kind: rule
title: "Route automation-link build problems from the diagnostics"
summary: "Read for: automation link not ready, build assigned but not ready, build_missing, download expired or timed out"
rule:
  groups: [devices, diagnosis]
  when: { tools: [list_agent_diagnostics], codes: [build_missing, download_access_expired, download_unavailable, download_timed_out] }
  level: text
  source: "devices/automation-bridge.md:44, devices/automation-bridge.md:46, devices/device-states.md:45"
---
## Do
- When a build is assigned but the automation link is still not ready after a few minutes, read list_agent_diagnostics.
- Route build_missing, download_access_expired, download_unavailable or download_timed_out to the automation-link case card (cases/wda).
## Why
- These values say the build itself never reached the phone, which only the build path can fix; waiting longer does not.
