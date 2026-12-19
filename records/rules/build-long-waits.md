---
id: rules/build-long-waits
kind: rule
title: "Use several waits for pauses longer than 10 seconds"
summary: "Read for: long pause, wait tool, wait inside step"
rule:
  groups: [build]
  level: text
  source: "build/3-steps.md:39"
---
## Do
- Ask the step for several waits when a pause must be longer than 10 seconds.
## Why
- The phone wait tool waits at most 10 seconds per call.
