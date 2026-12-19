---
id: rules/secrets-never-type-passcode
kind: rule
title: "Never type the phone passcode or a one-time code"
summary: "Read for: phone locked, after reboot, passcode off check, Enable UI Automation prompt, type text"
rule:
  groups: [secrets, devices]
  when: { tools: [device_action, device_detail], codes: [] }
  level: text
  source: "devices/never-do.md:21, devices/never-do.md:23, devices/phone-locked.md:26, devices/fix-on-the-pc.md:18, cases/phone-readiness.md:95, cases/phone-readiness-more.md:96, cases/wda.md:110"
---
## Do
- Ask the user to unlock the phone and enter the passcode on it, then read device_detail again.
- Suggest Auto-Lock set to Never on a farm phone.
## Don't
- Type the phone passcode, a password or a one-time code, even with type text and even if the user agrees.
- Ask for the passcode, or turn the passcode off as a fix.
## Why
- A passcode typed by you passes through the chat and logs; it belongs only on the phone.
