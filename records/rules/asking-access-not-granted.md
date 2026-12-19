---
id: rules/asking-access-not-granted
kind: rule
title: "Access not active: send the user to the browser"
summary: "Read for: access not granted, access expired, no plan, choose a plan"
rule:
  groups: [asking]
  level: refuse
  source: "explain/errors.md:19"
---
## Do
- Say the user's Titan access isn't active and tell them to open Titan in the browser to choose or request a plan.
## Don't
- Try to turn access on yourself.
## Why
- The server refuses every call without active access, and only the user can choose a plan.
