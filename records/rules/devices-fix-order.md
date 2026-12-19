---
id: rules/devices-fix-order
kind: rule
title: "Fix the first broken link: USB, Trust, tunnel, automation link"
summary: "Read for: automation link not ready, fix order, wda install failed, stuck probes"
rule:
  groups: [devices, diagnosis]
  when: { tools: [device_detail], codes: [wda_install_failed, wda_proxy_timeout, wda_proxy_rejected] }
  level: text
  source: "cases/phone-readiness-more.md:85, cases/wda.md:13, cases/usb-and-trust.md:23, devices/agent-diagnostics.md:42, devices/automation-bridge.md:47, devices/automation-bridge.md:48"
---
## Do
- Read device_detail first and fix the first broken prerequisite in order: USB, Trust, tunnel, then the automation link.
- Fix the tunnel yourself before touching the automation link.
## Why
- Each link needs the one before it: the automation link cannot start without a ready tunnel.
