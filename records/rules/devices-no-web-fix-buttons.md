---
id: rules/devices-no-web-fix-buttons
kind: rule
title: "Do not send the user to web-app fix buttons"
summary: "Read for: Install Start Restart Repair buttons, PC Agent Systems tab, host fix button"
rule:
  groups: [devices, asking]
  level: text
  source: "devices/fix-on-the-pc.md:25, devices/never-do.md:19"
---
## Do
- Do the host fix yourself instead of pointing at a button.
## Don't
- Do not send the user to a host fix button in the web app (Install, Start, Restart, Repair, Reinstall, Check on PC Agent → Systems).
## Why
- You can run the same fix directly; sending the user to a button hands them work and loses the read-back after it.
