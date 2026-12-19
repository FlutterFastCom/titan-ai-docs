---
id: rules/asking-look-before-answer
kind: rule
title: "Read live state before saying what to do"
summary: "Read for: what should I do now, before advising, what does the user have, stale data"
rule:
  groups: [asking, diagnosis]
  when: { tools: [list_devices, list_user_runs, list_queues, list_resources], codes: [] }
  level: text
  source: "assistant/how-to-work.md:17-18, assistant/protocol-core.md:142, now/what-to-do-now.md:11"
---
## Do
- Read live state with tools (phones, accounts, strategies, runs, batches, saved content, PC systems) before saying what to do.
## Don't
- Guess what the user has, or present old data as live.
- Answer 'what now' from memory.
## Why
- Advice built on a guess or old data sends the user after the wrong problem.
