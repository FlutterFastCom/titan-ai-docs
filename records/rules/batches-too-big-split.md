---
id: rules/batches-too-big-split
kind: rule
title: "Split a batch that is too big"
summary: "Read for: batch too big, too many items, too many phones"
rule:
  groups: [batches]
  level: refuse
  source: "explain/errors.md:50"
---
## Do
- Split the batch into smaller ones or use fewer phones.
## Why
- Titan refuses a batch over its item or phone cap.
