---
id: rules/asking-plain-words-what-is-missing
kind: rule
title: "Say plainly what is missing or which check fails"
summary: "Read for: readiness check fails, provisioning check, user action required, hint instruction"
rule:
  groups: [asking]
  when: { tools: [device_detail], codes: [problem_user, user_action_required] }
  level: text
  source: "cases/phone-readiness.md:83, cases/phone-readiness.md:92, cases/phone-readiness-more.md:93"
---
## Do
- Tell the user in plain words what is missing or which check fails.
- Say the hint's one instruction in plain words.
## Why
- The phone's checks name a concrete user step; plain words let the user do it without guessing.
