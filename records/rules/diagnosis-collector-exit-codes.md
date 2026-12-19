---
id: rules/diagnosis-collector-exit-codes
kind: rule
title: "React to the collector's exit code"
summary: "Read for: collector exit code, collector failed, exit 2, download failed, 429"
rule:
  groups: [diagnosis]
  level: text
  source: "devices/collect-logs.md:84, devices/collect-logs.md:86"
---
## Do
- Exit 2: correct the preset, flag or addon list from the page, then run again.
- Exit 1 or a failed download: run it once more, after a 429 wait a minute first.
- Still failing: use 'Without the collector' and put the exit code in your note to the manager.
## Why
- Exit 2 is your input, exit 1 is usually transient; one retry tells them apart without looping.
