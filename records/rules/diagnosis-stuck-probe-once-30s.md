---
id: rules/diagnosis-stuck-probe-once-30s
kind: rule
title: "For a stuck probe, check once more after 30 seconds"
summary: "Read for: probe_timeout, probe stuck, measuring lost, liveness stalled"
rule:
  groups: [diagnosis, devices]
  when: { tools: [wait_seconds, device_detail], codes: [probe_timeout, probe_failed, measuring_lost, dependency_unready, missing_deps] }
  level: text
  source: "cases/phone-readiness-more.md:84, devices/device-states.md:85, devices/device-states.md:86"
---
## Do
- Check a stuck probe again once after 30 seconds (wait_seconds).
- Still stuck: read the local log on the PC (F7).
## Why
- A probe often settles within half a minute; one recheck separates a slow probe from a real fault without looping.
