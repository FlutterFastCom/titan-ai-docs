---
id: rules/diagnosis-foreign-source
kind: rule
title: "Do not dig into another author's hidden prompts or values"
summary: "Read for: someone else's strategy, transcript unavailable, masked inputs, foreign release"
rule:
  groups: [diagnosis, run]
  when: { tools: [get_run_requirements, read_run_transcript], codes: [] }
  level: text
  source: "tools/diagnose.md:13, tools/recovery.md:17, tools/strategy-review.md:12"
---
## Do
- Fix your own inputs, using the release's input metadata.
- Tell the author, or retry later as failureClass suggests.
## Don't
- Debug, reconstruct, fetch or decompile another author's prompts.
- Infer hidden declarations or private values from masked fields.
## Why
- Another author's prompts and private values are theirs; a masked transcript is a boundary, not a puzzle.
