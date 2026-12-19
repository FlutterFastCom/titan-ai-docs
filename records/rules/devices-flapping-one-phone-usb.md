---
id: rules/devices-flapping-one-phone-usb
kind: rule
title: "One phone flapping: check its USB"
summary: "Read for: one phone flapping, phone keeps reconnecting, others fine"
rule:
  groups: [devices]
  level: text
  source: "devices/offline-or-flapping.md:31"
---
## Do
- If one phone keeps flipping while the others are fine, check its USB (devices/phone-not-detected step 1).
## Why
- A shared agent would affect every phone; a single flapping phone points to its own cable or port.
