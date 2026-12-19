---
id: rules/devices-access-not-granted-no-retry
kind: rule
title: "Access not granted: send the user to the plan flow, no retry"
summary: "Read for: access_not_granted, phone control refused, no plan or trial"
rule:
  groups: [devices, asking]
  when: { tools: [device_action, get_device_screen], codes: [access_not_granted] }
  level: refuse
  source: "devices/control-the-phone.md:15"
---
## Do
- On access_not_granted, tell the user to open Titan in the browser and follow the plan or trial flow.
## Don't
- Do not retry the call.
## Why
- Titan refuses phone control without active access; a retry gets the same refusal until the user chooses a plan.
