---
id: rules/devices-no-antivirus-exclusion
kind: rule
title: "Antivirus exclusion is not the fix"
summary: "Read for: discovery exhausted, Windows busy, antivirus"
rule:
  groups: [devices]
  level: text
  source: "cases/usb-and-trust.md:71"
---
## Don't
- Treat excluding Titan's folder from antivirus as the fix for phones dropping out on a busy Windows PC.
## Why
- The cause is a slow phone-listing tool on old agents; updating the agent fixes it.
