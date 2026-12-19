---
id: rules/build-library-proof-run
kind: rule
title: "Prove install from an absent app, uninstall from a present one"
summary: "Read for: library proof, install proof, uninstall proof, unhelped run"
rule:
  groups: [build, run]
  when: { tools: [submit_library_entry], codes: [] }
  level: text
  source: "build/8-enter-the-library.md:23"
---
## Do
- Prove an install with the app ABSENT at the start and an uninstall with it PRESENT, on a run nobody helped.
## Don't
- Submit an isTest strategy.
## Why
- A green run proves nothing when the result was already there; test strategies never enter the library.
