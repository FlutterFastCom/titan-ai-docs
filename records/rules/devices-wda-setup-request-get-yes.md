---
id: rules/devices-wda-setup-request-get-yes
kind: rule
title: "Get a yes before Request setup for the automation link"
summary: "Read for: request setup, wda not assigned, setup declined, setup failed, phone limit reached"
rule:
  groups: [devices, asking]
  when: { tools: [device_detail], codes: [wda_assignment_missing] }
  level: text
  source: "cases/wda.md:52, cases/wda.md:53, cases/wda.md:54, devices/agent-diagnostics.md:40, devices/automation-bridge.md:33, devices/connect-a-phone.md:60, explain/device-and-app-codes.md:22"
---
## Do
- Before Request setup, say it sends the phone to a Titan manager for review and cannot be taken back, and get a yes.
- Already requested: do nothing and read again later.
- Declined or Setup failed: the user contacts Titan support.
- Phone limit reached: change the plan or remove a phone.
## Why
- The request cannot be withdrawn in the app, even by removing the phone.
