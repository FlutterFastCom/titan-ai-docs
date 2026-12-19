---
id: rules/diagnosis-device-rate-limit
kind: rule
title: "Honour a phone command rate limit's retry delay"
summary: "Read for: device_command_rate_limited, device_busy, phone busy, too many phone commands"
rule:
  groups: [diagnosis, devices]
  when: { tools: [device_action, wait_seconds], codes: [device_command_rate_limited, device_busy] }
  level: refuse
  source: "tools/phone-control.md:10, devices/control-the-phone.md:53, devices/control-the-phone.md:55"
---
## Do
- On device_command_rate_limited wait retryAfterSeconds (wait_seconds), then continue.
- On device_busy, know there is no stated delay: wait briefly and read the phone before the next command.
## Why
- The server refuses phone commands until the delay passes; sending early only gets refused again.
