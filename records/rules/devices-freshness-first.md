---
id: rules/devices-freshness-first
kind: rule
title: "Check freshness first; fresh is not ready"
summary: "Read for: snapshot freshness, stale data, cached screenshot, last known rows"
rule:
  groups: [devices, diagnosis]
  when: { tools: [get_host_deps, device_detail, list_devices, screen_thumb_jpeg, screen_latest_jpeg, get_device_screen], codes: [] }
  level: text
  source: "devices/fix-on-the-pc.md:30, devices/host-deps.md:9, devices/host-deps.md:18, devices/index.md:22, tools/getting-started.md:25, tools/recovery.md:21, tools/phone-control.md:10"
---
## Do
- Check snapshot freshness first and tell the user how old the frames and data are.
- After freshness, read readiness, because a fresh phone can still be not ready.
## Don't
- Do not treat stale data, last-known rows or a cached image as live truth.
## Why
- Old values describe a past state; acting on them sends the user after problems that are gone or misses new ones.
