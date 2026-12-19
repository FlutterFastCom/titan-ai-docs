---
id: rules/build-network-reset
kind: rule
title: "Network reset step: irreversible, supervised, ask what new IP means"
summary: "Read for: reset network settings, new IP, restart eSIM, network reset recipe"
rule:
  groups: [build, devices]
  level: text
  source: "recipes/network-reset.md:10-23"
---
## Do
- Mark the reset step irreversible.
- Require a supervised iPhone set to English, awake and unlocked at the start.
- Test the variant without WDA on one phone first.
- When the user says new IP or restart the eSIM, ask whether they mean airplane mode, a restart or an eSIM change.
## Don't
- Tell the user the design is 'not proven'; that is a builder note.
## Why
- A reset cannot be undone and is not the same as airplane mode, a restart or an eSIM change.
