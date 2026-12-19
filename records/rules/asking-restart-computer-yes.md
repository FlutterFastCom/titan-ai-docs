---
id: rules/asking-restart-computer-yes
kind: rule
title: "Restart the computer only with a reason and a yes"
summary: "Read for: restart the PC, phone still not detected, Windows USB problem, reboot computer"
rule:
  groups: [asking, devices]
  level: text
  source: "devices/usb-service-windows.md:32"
---
## Do
- Restart the computer only after telling the user why and getting their yes.
## Why
- A restart interrupts everything else the user is doing on that PC.
