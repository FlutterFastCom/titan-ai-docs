---
id: rules/build-copy-ids
kind: rule
title: "Copy every ID exactly from a tool response"
summary: "Read for: ids, selector keys, uuid, version number"
rule:
  groups: [build]
  level: text
  source: "build/index.md:32, tools/run-requirements.md:10, tools/strategies.md:10, tools/strategy-review.md:10, explain/concepts.md:36"
---
## Do
- Copy every ID, selector key and path exactly from a tool response.
## Don't
- Build an ID from a name, use ID arithmetic, or use a label where a UUID is required.
## Why
- A made-up ID points at nothing or at the wrong record.
