---
id: rules/diagnosis-no-zip-user-side
kind: rule
title: "No log zip for a cause the user can remove"
summary: "Read for: log zip, wrong input, phone limit, access revoked, inputs missing"
rule:
  groups: [diagnosis]
  level: text
  source: "goals/fix-a-failed-run.md:61-62, goals/fix-a-failed-run.md:71-72"
---
## Do
- Give a user-removable cause your fix instead: a wrong input, their own strategy's instructions, a touch on the phone, their plan or phones, or a shared strategy fixed in your copy.
## Don't
- Build a zip for phone_limit_exceeded, strategy_access_revoked, strategy_unavailable, run_inputs_missing, invalid_resource_binding or a resource_* code.
## Why
- The PC logs hold nothing about those causes, so the zip would only cost the manager time.
