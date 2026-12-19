---
id: rules/devices-phone-limit-check
kind: rule
title: "Check the phone limit before saying all is ready"
summary: "Read for: over phone limit, ready check, phone limit exceeded, what to do now"
rule:
  groups: [devices, run]
  when: { tools: [get_device_summary, create_run], codes: [phone_limit_exceeded] }
  level: refuse
  source: "now/what-to-do-now.md:15-17, now/what-to-do-now.md:37"
---
## Do
- Check overPhoneLimit in get_device_summary before saying everything is ready.
- When over the limit, tell the user to remove phones in Devices or change the plan in Settings, Billing.
## Why
- Being over the plan limit blocks run creation even when every phone reads ready.
