---
id: rules/devices-dont-promise-unsupported
kind: rule
title: "Do not promise what phone control cannot do"
summary: "Read for: phone control limits, Back button, install app via phone control, VPN or Wi-Fi via phone control"
rule:
  groups: [devices, asking]
  when: { tools: [device_action], codes: [] }
  level: text
  source: "devices/control-the-phone.md:61, devices/control-the-phone.md:63"
---
## Don't
- Do not promise Back, opening links, installing or deleting apps, clearing data, network reset, VPN, Wi-Fi passwords or erasing through phone control.
## Why
- Phone control only taps, goes Home and launches or closes apps; promising more sets up a failure the user sees.
