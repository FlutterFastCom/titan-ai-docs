---
id: rules/devices-not-ready-route
kind: rule
title: "Phone not ready: follow the device pages"
summary: "Read for: device_not_ready, snapshot_stale, usb_detached, screen_asleep, tunnel_failed, wda_not_ready"
rule:
  groups: [devices]
  when: { tools: [create_run, play_run, device_action], codes: [device_not_ready, snapshot_stale, agent_disconnected, device_trust_pending, usb_detached, screen_asleep, tunnel_failed, wda_not_ready] }
  level: refuse
  source: "explain/errors.md:38, explain/errors.md:40, explain/errors.md:41, explain/device-and-app-codes.md:53, build/5-run-it.md:20, build/5-run-it.md:43, build/5-run-it.md:44"
---
## Do
- Tell the user the phone is not ready and follow devices/index; for tunnel or automation link go to devices/tunnel-down or devices/automation-bridge.
- For Trust, USB or sleep, ask the user to tap Trust, plug in or unlock, then check again.
## Why
- Titan refuses to run on a phone that is not ready; each code has its own fix page.
