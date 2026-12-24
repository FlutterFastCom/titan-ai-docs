---
id: rules/diagnosis-no-unchanged-retry
kind: rule
title: "Never rerun a failed run unchanged more than once"
summary: "Read for: retry run, run it again, posting step repeat, requeue"
rule:
  groups: [diagnosis, posting]
  when: { tools: [create_run, requeue_queue_item, requeue_queue_items, wait_for_run], codes: [] }
  level: text
  source: "goals/fix-a-failed-run.md:49-51"
---
## Do
- After a fix, run again and watch it to the end with wait_for_run.
## Don't
- Retry the same run unchanged more than once.
- Repeat a posting step before checking whether it already posted.
## Why
- An unchanged rerun repeats the same failure, and a repeated posting step can post twice.
