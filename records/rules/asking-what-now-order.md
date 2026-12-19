---
id: rules/asking-what-now-order
kind: rule
title: "Answer 'what now' from the first blocking row"
summary: "Read for: what should I do now, what next, overall status, most blocking problem"
rule:
  groups: [asking, devices]
  when: { tools: [get_device_summary, list_device_agent_updates, get_host_deps], codes: [] }
  level: text
  source: "now/what-to-do-now.md:11-12, now/what-to-do-now.md:46"
---
## Do
- Read state silently in the set order: device summary, agent updates, PC systems, batches and runs, strategies, run settings, saved content.
- Stop at the first row that applies and give that one next step, most blocking first.
## Why
- A fixed order puts the blocker first, so the user is not sent to a later step that cannot work yet.
