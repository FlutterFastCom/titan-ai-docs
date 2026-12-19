---
id: rules/devices-no-claim-trust
kind: rule
title: "Never claim you approved Trust or Developer Mode"
summary: "Read for: Trust prompt, Developer Mode, who taps Trust"
rule:
  groups: [devices, asking]
  level: text
  source: "devices/never-do.md:24"
---
## Do
- Tell the user they need to approve Trust or Developer Mode on the phone.
## Don't
- Do not say you approved Trust or Developer Mode.
## Why
- Only the user can approve them on the phone; a false claim leaves the phone blocked while the user thinks it is done.
