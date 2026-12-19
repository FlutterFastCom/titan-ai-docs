---
id: rules/devices-locked-confirm-first
kind: rule
title: "Ask to unlock only when the lock is confirmed"
summary: "Read for: phone locked, screen asleep, screen unknown, device_screen_unavailable"
rule:
  groups: [devices, asking]
  when: { tools: [get_device_screen, device_detail], codes: [device_screen_unavailable] }
  level: text
  source: "devices/phone-locked.md:9, devices/phone-locked.md:14, devices/phone-locked.md:17, devices/phone-locked.md:21, devices/phone-locked.md:22, devices/device-states.md:46, cases/phone-readiness.md:35"
---
## Do
- Confirm a lock with a fresh get_device_screen and device_detail.
- Ask the user to unlock only when the phone is confirmed locked or asleep.
- On unknown or device_screen_unavailable, follow whatever else is not ready.
## Don't
- Do not ask the user to unlock because the screen reads unknown or the capture was refused.
## Why
- A refused capture proves nothing about the lock, and no locked value is reported; asking anyway sends the user after the wrong problem.
