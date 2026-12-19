---
id: rules/build-text-over-length
kind: rule
title: "Text over length: shorten or raise the limit"
summary: "Read for: text too long, over length, length limit"
rule:
  groups: [build]
  level: text
  source: "explain/codes-run-text-media.md:23"
---
## Do
- In your own strategy, shorten the instructions or raise the length limit in the saved prompt.
## Why
- The text came out longer than the limit twice in a row, so running again alone will not help.
