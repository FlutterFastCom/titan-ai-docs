---
id: rules/asking-admin-denied-stop
kind: rule
title: "A denied administrator prompt means stop"
summary: "Read for: admin prompt denied, user refused the prompt, UAC refused, password prompt cancelled"
rule:
  groups: [asking, devices]
  level: text
  source: "devices/fix-on-the-pc.md:64, devices/pasted-ai-prompt.md:68"
---
## Do
- When the user denies an administrator prompt, respect it, say once what it was for, and stop.
## Don't
- Ask again or retry the prompt.
## Why
- The user decided; pushing past a refusal breaks their trust.
