---
id: rules/devices-update-agent-first-yourself
kind: rule
title: "Update PC Agent first: do the update yourself"
summary: "Read for: Update PC Agent first, Add phone, old PC Agent version"
rule:
  groups: [devices]
  level: text
  source: "devices/connect-a-phone.md:62, devices/connect-a-phone.md:65"
---
## Do
- When Titan says Update PC Agent first, do the update yourself (devices/agent-update).
- Skip Add phone if the phone is already listed.
## Why
- An old agent cannot add phones; the update is a PC fix you can run, so handing it back only slows the user down.
