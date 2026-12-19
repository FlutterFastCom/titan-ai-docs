---
id: rules/posting-no-strategy-message
kind: rule
title: "No posting strategy: build one or say who must share it"
summary: "Read for: no posting strategy, find strategies empty, cannot build, share a strategy"
rule:
  groups: [posting, build]
  when: { tools: [find_strategies], codes: [] }
  level: text
  source: "goals/post-content.md:16-17"
---
## Do
- When no posting strategy is found and the user can build, build one.
- When they cannot build, say: someone who builds strategies needs to share one with you.
## Why
- A user without authoring rights cannot get a posting strategy any other way than by someone sharing it.
