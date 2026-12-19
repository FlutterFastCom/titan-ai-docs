---
id: rules/build-revisions-decimal-strings
kind: rule
title: "Keep revisions as exact strings and send expectedRevision"
summary: "Read for: replace resource, delete resource, expectedRevision, revision"
rule:
  groups: [build]
  when: { tools: [write_resources], codes: [] }
  level: text
  source: "tools/resource-types.md:10"
---
## Do
- Keep each revision as the exact decimal string returned.
- Send expectedRevision on every replace and delete.
## Why
- A stale or reformatted revision refuses the whole batch.
