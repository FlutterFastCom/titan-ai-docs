---
id: rules/asking-screen-prompt-user-taps
kind: rule
title: "Have the user tap prompts only the phone can answer"
summary: "Read for: prompt on the phone screen, fixed flow rejected, automation link refused, system dialog"
rule:
  groups: [asking, devices]
  level: text
  source: "cases/phone-readiness.md:105, cases/wda.md:174"
---
## Do
- When the screen shows a prompt only the phone can answer, ask the user to tap it.
## Why
- Some system prompts cannot be answered remotely; only a touch on the phone clears them.
