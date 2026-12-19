---
id: rules/posting-ask-before-post-send-delete
kind: rule
title: "Ask before tapping Post, Send, Delete or Log out"
summary: "Read for: control the phone, tap Post, tap Delete, log out"
rule:
  groups: [posting, asking]
  when: { tools: [device_action], codes: [] }
  level: text
  source: "devices/control-the-phone.md:71, devices/control-the-phone.md:72"
---
## Do
- Ask the user first before you tap Post, Send, Delete or Log out yourself.
- Leave posting to the strategy, after its private test.
## Why
- These taps have real, lasting effects on the account; other phone-control taps can be done without asking.
