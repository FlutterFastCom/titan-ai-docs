---
id: rules/build-check-rows-and-preview
kind: rule
title: "Check rows yourself and preview before a big write"
summary: "Read for: write many rows, no dry run, preview rows, import content"
rule:
  groups: [build, asking]
  when: { tools: [write_resources], codes: [] }
  level: text
  source: "build/1-content.md:37"
---
## Do
- Check every row against the schema yourself before writing.
- Show the user a short plain preview before writing more than a few rows.
## Why
- There is no dry-run, and a batch commits all rows together or none.
