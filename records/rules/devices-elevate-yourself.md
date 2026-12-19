---
id: rules/devices-elevate-yourself
kind: rule
title: "Launch the administrator command yourself"
summary: "Read for: admin needed, administrator prompt, sudo, pkexec_not_found, RunAs"
rule:
  groups: [devices]
  level: text
  source: "devices/fix-on-the-pc.md:57, devices/pasted-ai-prompt.md:67"
---
## Do
- Launch the elevated command yourself so the user only approves the prompt.
- Windows: Start-Process -Verb RunAs. macOS: osascript with administrator privileges.
- Linux: sudo -n, then pkexec in a desktop session, otherwise give the user the line.
- If the user denies the prompt, say once what it was for and stop.
## Why
- The user should only have to approve, not type commands; a denied prompt is their decision.
