---
id: rules/run-poll-with-wait
kind: rule
title: "After a 202, wait for the state to change"
summary: "Read for: 202, accepted, retryAfterSeconds, poll"
rule:
  groups: [run, diagnosis]
  when: { tools: [play_run, advance_run, wait_for_run, wait_for_queue, wait_seconds], codes: [] }
  level: text
  source: "tools/getting-started.md:23, tools/requests-and-retries.md:10"
---
## Do
- After play_run or advance_run returns 202, wait with wait_for_run (a batch: wait_for_queue), then read the state.
- Respect retryAfterSeconds; use wait_seconds between any other repeated live-state polls.
## Don't
- Treat a wait or a 202 as proof the work is complete.
## Why
- A 202 only means accepted, and a wait reserves nothing and proves no change.
