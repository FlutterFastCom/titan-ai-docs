---
id: rules/description-estimated-minutes
kind: rule
title: "Set estimated minutes from the steps"
summary: "Read for: estimated minutes, how long a run takes, run duration, presentation fields"
rule:
  groups: [description]
  when: { tools: [update_strategy_metadata], codes: [] }
  level: text
  source: "build/4-make-it-live.md:30"
---
## Do
- Set estimatedMinutes to your whole-minute estimate of one run, counting its steps, loops and waits.
## Why
- Users plan their phones' time around it; a guess unrelated to the steps misleads them.
