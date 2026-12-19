---
id: rules/devices-tunnel-typed-restart-yourself
kind: rule
title: "Run the typed tunnel restart yourself"
summary: "Read for: tunnel start failed, tunnel proof failed, tunnel failed, task cannot be found"
rule:
  groups: [devices]
  when: { tools: [host_deps_action, get_host_deps, device_detail], codes: [tunnel_start_failed, tunnel_proof_failed, tunnel_failed] }
  level: text
  source: "devices/agent-diagnostics.md:44, devices/device-states.md:58, devices/device-states.md:44, devices/tunnel-down.md:26, devices/tunnel-down.md:28, devices/tunnel-down.md:33, devices/tunnel-down.md:35"
---
## Do
- On a tunnel failure, run the typed tunneld restart yourself per the tunnel-down page, then read again.
## Don't
- Send the user to a button or ask them to fix the tunnel.
## Why
- The typed restart is a fix you can do yourself; the user has nothing to do for it.
