---
id: rules/devices-no-edit-installed-weaken-security
kind: rule
title: "Never edit Titan's files or weaken security"
summary: "Read for: host-deps fix, network failure, firewall, pip install into Titan"
rule:
  groups: [devices]
  level: text
  source: "devices/fix-on-the-pc.md:53, devices/fix-on-the-pc.md:54, devices/never-do.md:14, devices/offline-or-flapping.md:30"
---
## Don't
- Do not edit, replace or pip-install into Titan's installed files.
- Do not weaken permissions, the firewall or security checks.
- Do not change network, VPN or firewall settings yourself.
## Why
- Changed installed files break updates and checks, and weakened security exposes the user's PC; reinstalling is the supported fix.
