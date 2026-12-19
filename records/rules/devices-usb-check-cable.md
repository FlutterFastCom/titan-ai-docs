---
id: rules/devices-usb-check-cable
kind: rule
title: "Phone not detected: check USB, then cable steps"
summary: "Read for: phone not detected, no Apple device, try another cable, tap Trust"
rule:
  groups: [devices, asking]
  when: { tools: [device_detail], codes: [] }
  level: text
  source: "devices/phone-not-detected.md:26, devices/phone-not-detected.md:31"
---
## Do
- Check USB first with the terminal.
- If no Apple device shows, ask the user to unlock, plug in directly with a data cable, tap Trust, and try another cable or port.
- Read device_detail after each step.
## Why
- The terminal check shows whether the PC sees the phone at all, which decides whether cable steps are needed.
