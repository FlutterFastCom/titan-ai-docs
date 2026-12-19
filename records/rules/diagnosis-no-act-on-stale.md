---
id: rules/diagnosis-no-act-on-stale
kind: rule
title: "Act only on a fresh read, never a retained or unknown value"
summary: "Read for: stale value, retained, host_dep_undetermined, unknown check, old snapshot"
rule:
  groups: [diagnosis]
  when: { tools: [get_host_deps, device_detail], codes: [host_dep_undetermined] }
  level: text
  source: "cases/phone-readiness-more.md:40, cases/phone-readiness-more.md:83, cases/host-deps.md:57, cases/host-deps.md:96, cases/usb-and-trust.md:38, devices/collect-logs.md:118"
---
## Do
- Confirm the report is fresh and the agent connected, then act only on what a new read shows.
## Don't
- Act on a retained or old value, or on an undetermined or unknown row.
## Why
- A retained value describes the past and an unknown row proves nothing; a fix based on either can break a working setup.
