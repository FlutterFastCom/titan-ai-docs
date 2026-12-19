---
id: rules/diagnosis-unauthenticated-lookup
kind: rule
title: "On a sign-in refusal, look the code up before asking anything"
summary: "Read for: unauthenticated, key not working, signed out, auth error"
rule:
  groups: [diagnosis, asking]
  level: text
  source: "assistant/protocol-core.md:14"
---
## Do
- Look the code up in explain/codes-auth before asking the user anything.
- Say the plain meaning and do the fix.
## Don't
- Show the code to the user.
## Why
- Most sign-in codes have a fix you can do or a plain step for the user; a raw code helps nobody.
