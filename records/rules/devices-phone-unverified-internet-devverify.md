---
id: rules/devices-phone-unverified-internet-devverify
kind: rule
title: "Phone unverified: check internet and developer verification"
summary: "Read for: phone offline or unverified, Unable to Verify App, developer verification"
rule:
  groups: [devices, asking]
  when: { tools: [get_device_screen, device_detail, list_agent_diagnostics], codes: [phone_offline_or_unverified] }
  level: text
  source: "devices/agent-diagnostics.md:47, cases/wda.md:99, cases/wda.md:102"
---
## Do
- Read get_device_screen and device_detail, and check the PC's own network.
- Then ask the user to check the iPhone has internet and its developer verification is confirmed, unlock it and wait.
## Why
- The phone verifies the automation app over the internet; without it or the confirmation the link cannot start.
