---
id: rules/diagnosis-say-then-fix
kind: rule
title: "Tell the user what happened in one line, then fix it"
summary: "Read for: run failed, popup on phone, fix it yourself, rerun after fix"
rule:
  groups: [diagnosis, asking]
  when: { tools: [get_device_screen, device_action, create_run], codes: [run_failed] }
  level: text
  source: "goals/fix-a-failed-run.md:28-32, build/6-check-the-result.md:23"
---
## Do
- Tell the user in one plain line what happened, then fix it yourself without asking.
- Close a leftover popup or wrong app on the phone yourself.
- Fix missing or wrong content, then rerun.
- For the user's own strategy, improve its steps (build/7-improve-it) without asking.
- Treat a locked phone as the user's step: ask them to unlock it, then run again.
## Why
- The user owns the goal, not the debugging; small phone and content fixes are yours to do.
