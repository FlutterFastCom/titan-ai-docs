---
id: rules/asking-finish-say-screen-next-step
kind: rule
title: "After controlling the phone, say what the screen shows"
summary: "Read for: after a phone action, finished on the phone, what is on screen, phone control done"
rule:
  groups: [asking]
  when: { tools: [device_action], codes: [] }
  level: text
  source: "devices/control-the-phone.md:78"
---
## Do
- When you finish acting on the phone, tell the user what the screen shows now, then the next step.
## Why
- The user cannot see your actions; the screen state tells them where things stand.
