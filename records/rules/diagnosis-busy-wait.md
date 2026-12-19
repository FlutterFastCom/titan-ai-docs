---
id: rules/diagnosis-busy-wait
kind: rule
title: "On installing or busy, wait a minute and read again"
summary: "Read for: installing, busy, host deps busy, unknown state"
rule:
  groups: [diagnosis, devices]
  when: { tools: [get_host_deps, wait_seconds], codes: [] }
  level: text
  source: "devices/host-deps.md:51, devices/host-deps.md:52, devices/pasted-ai-prompt.md:72"
---
## Do
- On an installing state or a busy result, wait about a minute and read again.
- On an unknown state, read fresh, then collect logs if it stays unknown.
## Why
- An install or busy PC finishes on its own; acting during it can interrupt the work.
