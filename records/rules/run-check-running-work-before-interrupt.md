---
id: rules/run-check-running-work-before-interrupt
kind: rule
title: "Check running work before dropping phone connections"
summary: "Read for: restart tunnel, restart agent, update agent, usbmuxd, interrupt"
rule:
  groups: [run, devices]
  when: { tools: [list_user_runs, list_queues, host_deps_action], codes: [] }
  level: text
  source: "devices/fix-on-the-pc.md:67, devices/tunnel-down.md:27, devices/phone-not-detected.md:36, devices/usb-service-windows.md:26, devices/offline-or-flapping.md:20, devices/agent-update.md:21"
---
## Do
- Before a tunnel, Apple USB service or usbmuxd restart, or an agent stop, start, update or reinstall, read list_user_runs and list_queues.
- If work runs on a phone of that PC, say it will be interrupted and wait for yes.
- Have the user approve any installer or administrator prompt.
- With nothing running, do it after one line saying what you are doing.
## Why
- These fixes drop every phone connection on that PC and would break runs in progress.
