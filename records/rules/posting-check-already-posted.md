---
id: rules/posting-check-already-posted
kind: rule
title: "Check whether it already posted before touching the phone"
summary: "Read for: run failed while posting, stuck while posting, irreversible step, post twice"
rule:
  groups: [posting, run]
  when: { tools: [get_user_run, list_user_run_steps, device_action], codes: [irreversible_policy] }
  level: text
  source: "devices/control-the-phone.md:73, explain/codes-run-tools.md:60, explain/codes-run-text-media.md:12, explain/codes-run-email.md:13"
---
## Do
- When a run stopped in the middle of posting, check whether it already posted before you touch the phone or run again.
## Why
- Running again or tapping blindly can post the same content twice on a real account.
