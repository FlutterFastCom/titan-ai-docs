---
id: rules/devices-observability-lost-start-agent
kind: rule
title: "Observability lost: check and start the agent"
summary: "Read for: observability_lost, presence_source_down, presence_uncertain, phone gone"
rule:
  groups: [devices]
  when: { tools: [get_host_deps, device_detail], codes: [observability_lost, presence_source_down] }
  level: text
  source: "devices/device-states.md:63, devices/device-states.md:60"
---
## Do
- On observability_lost or presence_source_down, check whether the PC Agent runs and start it.
## Don't
- Do not tell the user the phone is gone because of these codes.
## Why
- These codes mean Titan lost its view of the phone, not that the phone left; the view comes back with the agent.
