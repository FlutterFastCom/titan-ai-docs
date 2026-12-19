---
id: rules/devices-no-reset-privacy-for-usb
kind: rule
title: "No Reset Location & Privacy for a phone the PC cannot see"
summary: "Read for: phone not detected, usb detached, charges but not seen"
rule:
  groups: [devices]
  when: { tools: [device_detail], codes: [usb_detached] }
  level: text
  source: "cases/usb-and-trust.md:61, devices/phone-not-detected.md:44"
---
## Do
- Ask for a data cable straight into a rear port, unlock the phone and tap Trust.
## Don't
- Advise a Reset Location & Privacy for a phone the PC does not see on USB.
## Why
- When USB is detached the cause is the cable, port, lock or Trust; the reset does not help and costs every trust.
