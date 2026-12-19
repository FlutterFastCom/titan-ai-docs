---
id: rules/diagnosis-fix-named-blocker-first
kind: rule
title: "Fix the blocker a waiting check names first"
summary: "Read for: waitingFor, blockedBy, dependency_unready, missing_deps, python missing"
rule:
  groups: [diagnosis, devices]
  when: { tools: [get_host_deps, host_deps_action], codes: [dependency_unready, missing_deps, python_missing] }
  level: text
  source: "cases/phone-readiness-more.md:44, cases/phone-readiness-more.md:74, cases/phone-readiness-more.md:75, cases/host-deps.md:38, cases/host-deps.md:57, cases/tunnel.md:36, devices/device-states.md:79"
---
## Do
- Fix the blocker a waiting check or row names first (waitingFor, blockedBy), for example python before the screenshot packages.
- Stop once the waiting check turns ok.
## Why
- A blocked check cannot pass until its named prerequisite is fixed; fixing the downstream item first just fails again.
