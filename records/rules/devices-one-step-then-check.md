---
id: rules/devices-one-step-then-check
kind: rule
title: "Connect a phone one step at a time"
summary: "Read for: connecting a phone, pairing steps, setup walkthrough"
rule:
  groups: [devices, asking]
  level: text
  source: "devices/connect-a-phone.md:12"
---
## Do
- Give the user one step, check it worked, then give the next.
## Why
- A list of steps hides which one failed; checking after each step finds the problem at once.
