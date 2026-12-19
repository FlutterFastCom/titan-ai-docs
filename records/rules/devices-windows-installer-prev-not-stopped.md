---
id: rules/devices-windows-installer-prev-not-stopped
kind: rule
title: "Windows installer could not stop the old agent"
summary: "Read for: installer could not confirm, previous agent running, reinstall Windows"
rule:
  groups: [devices]
  level: text
  source: "devices/agent-update.md:31, devices/connect-a-phone.md:29"
---
## Do
- Stop the old agent the clean way (the tray Quit agent only when the clean stop cannot), then run the installer again.
## Why
- Installing over a running agent leaves a broken or doubled install.
