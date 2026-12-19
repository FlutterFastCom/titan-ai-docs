---
id: rules/build-base-tools-only
kind: rule
title: "Build new strategies from base tools only"
summary: "Read for: new strategy tools, base tools, WDA, faster variant"
rule:
  groups: [build, devices]
  when: { tools: [create_tool_set], codes: [] }
  level: text
  source: "build/2-ai-steps.md:27"
---
## Do
- Build every step of a new strategy from the base tools only.
- Build a faster variant only when the user asks, from a proven base strategy.
## Don't
- Offer or mention WDA.
## Why
- Titan drives iOS 18+ phones with base control; WDA is not part of a new strategy.
