---
id: rules/diagnosis-uncertain-read-first
kind: rule
title: "After an uncertain result, read the state before acting again"
summary: "Read for: timeout, no reply, 202 accepted, unavailable, did it save"
rule:
  groups: [diagnosis]
  when: { tools: [write_resources, save_definition, create_run, edit_queue_draft], codes: [unavailable] }
  level: text
  source: "assistant/protocol-core.md:38, assistant/protocol-core.md:148, tools/getting-started.md:23, tools/requests-and-retries.md:10, tools/strategies.md:12, explain/concepts.md:38"
---
## Do
- Wait, then read the current state first.
- Treat a 202 as accepted, not done.
- Replay a keyed write only with the same key and the identical body.
## Don't
- Repeat an action whose result is uncertain (timeout, lost reply, 202, unavailable).
- Rely on a replay flag to tell you whether a write applied.
## Why
- The first call may already have applied; repeating it can create duplicates, a second run or a second post.
