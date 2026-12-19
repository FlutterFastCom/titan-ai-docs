---
id: rules/build-subs-released-first
kind: rule
title: "Release every called sub-strategy before the parent"
summary: "Read for: sub-strategy, call step, release parent, release order"
rule:
  groups: [build]
  when: { tools: [create_release, save_definition], codes: [] }
  level: text
  source: "build/3-steps.md:29, build/4-make-it-live.md:47, build/index.md:35, recipes/full-cycle.md:13-17, recipes/index.md:27-29"
---
## Do
- Build and release every called sub-strategy first, then the parent.
## Why
- A parent cannot be released while any exact called version lacks its own live release.
