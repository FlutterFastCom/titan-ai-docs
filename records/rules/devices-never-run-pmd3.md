---
id: rules/devices-never-run-pmd3
kind: rule
title: "Never run pymobiledevice3 or usbmux commands yourself"
summary: "Read for: pymobiledevice3, usbmux, tunnel problems, Developer Mode fail"
rule:
  groups: [devices]
  level: text
  source: "cases/wda.md:164, cases/usb-and-trust.md:70, devices/fix-on-the-pc.md:49, devices/fix-on-the-pc.md:50, devices/never-do.md:16, devices/tunnel-down.md:41, cases/tunnel.md:102"
---
## Don't
- Run, time or test any pymobiledevice3, pmd3 or usbmux command yourself.
## Why
- Your own tunnel commands next to Titan's break its tunnel and connection.
