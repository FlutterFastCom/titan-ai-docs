---
id: rules/batches-split-over-100
kind: rule
title: "Split writes over 100 rows"
summary: "Read for: more than 100, large import, many rows"
rule:
  groups: [batches]
  when: { tools: [write_resources], codes: [] }
  level: text
  source: "build/1-content.md:39"
---
## Do
- Split more than 100 rows into several writes, each with its own key.
## Why
- One write takes at most 100 rows.
