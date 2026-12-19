---
id: rules/build-run-counts-side-signal
kind: rule
title: "Treat run counts as a side signal only"
summary: "Read for: run counts, success rate, sufficient false, few runs, test strategies"
rule:
  groups: [build]
  when: { tools: [find_strategies], codes: [] }
  level: text
  source: "goals/build-a-strategy.md:42-46"
---
## Do
- Read the top 5 or so hits and prefer a real strategy over a test one.
- Read sufficient:false as too few runs to say, not as broken.
## Don't
- Drop a candidate for few runs or a low success count.
- Count a run someone helped by hand as passed.
## Why
- Failures are often bugs since fixed, and fewer than 5 runs says nothing about quality.
