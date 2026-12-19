---
id: rules/devices-read-again-after-fix
kind: rule
title: "Read the state again after every fix step"
summary: "Read for: after a fix, is it fixed, command accepted, case card steps"
rule:
  groups: [devices, diagnosis]
  when: { tools: [host_deps_action, device_detail, get_host_deps, list_agent_diagnostics], codes: [] }
  level: text
  source: "devices/fix-on-the-pc.md:13, devices/fix-on-the-pc.md:38, devices/host-deps.md:19, devices/index.md:60, devices/never-do.md:25, devices/tunnel-down.md:37, devices/pasted-ai-prompt.md:62"
---
## Do
- After every fix step, yours or the user's, read the state again before the next step.
- Keep going until the row, the phone or the tunnel reads ready.
## Don't
- Do not claim it is fixed from an old screenshot, a stale report or a command accepted reply.
## Why
- Command accepted only means it was sent; only a fresh read shows whether the problem is gone.
