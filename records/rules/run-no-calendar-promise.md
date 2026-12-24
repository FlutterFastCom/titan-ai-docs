---
id: rules/run-no-calendar-promise
kind: rule
title: "Never promise a calendar schedule"
summary: "Read for: every day at 9, schedule, daily, repeat"
rule:
  groups: [run, asking]
  level: text
  source: "goals/run-at-scale.md:123-124, recipes/repeat-with-pauses.md:16-17"
---
## Do
- Say that a calendar schedule is not confirmed to exist.
- Offer a long loop with a delay instead, and explain the delay counts from when the run begins.
## Don't
- Promise a calendar schedule such as "every day at 9:00".
## Why
- A schedule Titan does not have would silently never run.
