---
id: rules/run-assisted-stop-run-first
kind: rule
title: "Stop a stuck run before touching the phone"
summary: "Read for: stuck run, tap the phone, assisted, fix the phone"
rule:
  groups: [run, devices]
  when: { tools: [device_action, cancel_run], codes: [] }
  level: text
  source: "devices/control-the-phone.md:51, devices/control-the-phone.md:68"
---
## Do
- To free a stuck run, stop it first, fix the phone, then start a new run.
## Don't
- Act on the phone while a run is in progress.
## Why
- Any action on the phone during a run marks it assisted, so it can never count as passed.
