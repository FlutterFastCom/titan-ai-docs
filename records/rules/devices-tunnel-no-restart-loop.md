---
id: rules/devices-tunnel-no-restart-loop
kind: rule
title: "Never restart the tunnel in a loop"
summary: "Read for: tunnel flipping, observation failed, tunnel stale, restart tunneld"
rule:
  groups: [devices, diagnosis]
  when: { tools: [host_deps_action, wait_seconds, get_host_deps], codes: [observation_failed] }
  level: text
  source: "cases/tunnel.md:53, cases/tunnel.md:61, cases/tunnel.md:62, cases/tunnel.md:52, cases/tunnel.md:100"
---
## Do
- After the running-work check, send at most one tunneld restart, wait until it reads ready, then leave it alone at least five minutes.
## Don't
- Restart tunneld again while it still reads starting or keeps flipping.
## Why
- Each restart drops every tunnel, automation session and screenshot, so a restart loop is itself the outage.
