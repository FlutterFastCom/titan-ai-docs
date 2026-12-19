---
id: rules/build-library-keep-true
kind: rule
title: "Keep library entries true; ask before withdrawing"
summary: "Read for: library entry broke, withdraw library entry, resubmit, new version"
rule:
  groups: [build, asking]
  when: { tools: [withdraw_library_entry], codes: [] }
  level: text
  source: "build/8-enter-the-library.md:43, build/8-enter-the-library.md:44"
---
## Do
- After a fix release, prove the new version again and submit it.
- When a library release stops working, fix it.
## Don't
- Call withdraw_library_entry without asking the user.
## Why
- Withdrawing removes the strategy from everyone's recommended results.
