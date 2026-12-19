---
id: rules/diagnosis-unsent-codes-zip
kind: rule
title: "Codes current agents never send go to the log zip"
summary: "Read for: wda_launch_failed, developer_service_unavailable, agent_internal_failure, unexpected agent code"
rule:
  groups: [diagnosis, devices]
  when: { tools: [device_detail, list_agent_diagnostics], codes: [wda_launch_failed, developer_service_unavailable, agent_internal_failure] }
  level: text
  source: "devices/agent-diagnostics.md:43"
---
## Do
- If wda_launch_failed, developer_service_unavailable or agent_internal_failure appears, read device_detail, then build the Desktop zip.
## Why
- Current PC Agents do not send these codes, so one appearing means something unexpected that Titan's side must look at.
