---
id: rules/devices-tunnel-prereq-and-wait
kind: rule
title: "Tunnel down: check USB and Trust, then wait for recovery"
summary: "Read for: tunnel not ready, tunnel_start_failed, tunnel_proof_failed, phone link down"
rule:
  groups: [devices]
  level: text
  source: "devices/tunnel-down.md:9, devices/tunnel-down.md:17, devices/tunnel-down.md:19, devices/tunnel-down.md:20"
---
## Do
- Make sure USB and Trust are fine first.
- Ask the user to keep the phone plugged in, unlocked and awake.
- Wait about 2 minutes for Titan's own recovery before acting; diagnostic entries are not proof recovery is exhausted.
## Why
- The tunnel needs USB and Trust, and Titan retries it by itself; acting too early interrupts that recovery.
