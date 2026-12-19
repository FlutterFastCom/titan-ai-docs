---
id: rules/devices-wait-on-recovering
kind: rule
title: "Wait while Titan or the agent is already fixing it"
summary: "Read for: recovering, recovery in progress, installing, checking, automatic recovery"
rule:
  groups: [devices, diagnosis]
  when: { tools: [device_detail, wait_seconds], codes: [recovery_in_progress] }
  level: text
  source: "cases/phone-readiness.md:20, cases/phone-readiness.md:27, cases/phone-readiness.md:31, cases/phone-readiness.md:49, cases/phone-readiness.md:57, cases/phone-readiness-more.md:42"
---
## Do
- When readiness, lifecycle or guidance says recovering, installing, checking or wait, wait and read again.
## Don't
- Interfere with a recovery that Titan or the PC Agent is already running.
## Why
- Stepping in mid-recovery restarts or breaks the work that would have fixed it on its own.
