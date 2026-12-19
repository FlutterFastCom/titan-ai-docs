---
id: rules/devices-screen-read-unavailable
kind: rule
title: "An unusable screen read proves nothing about the lock"
summary: "Read for: screen unavailable, no screen frame, vision unavailable, is the phone locked"
rule:
  groups: [devices]
  when: { tools: [get_device_screen, device_detail], codes: [screen_frame_absent, device_screen_unavailable, device_vision_unavailable, device_vision_unmeasured, vision_unavailable, vision_unmeasured] }
  level: text
  source: "cases/phone-readiness-more.md:112, cases/phone-readiness-more.md:114, cases/phone-readiness-more.md:115, explain/device-and-app-codes.md:40, explain/device-and-app-codes.md:41"
---
## Do
- Judge the screen only with a fresh get_device_screen; cached thumbnails never show it now.
- On an unusable read, look at the screen state first and retry only the read a little later.
- Ask the user to wake and unlock only when the phone is confirmed locked or asleep.
- Repeated on a ready phone: collect the logs.
## Why
- These refusals are read-only and say nothing about the lock state; asking to unlock a phone that is not locked wastes the user's touch.
