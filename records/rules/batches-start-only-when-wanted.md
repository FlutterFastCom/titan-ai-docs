---
id: rules/batches-start-only-when-wanted
kind: rule
title: "Start a batch only when it should run"
summary: "Read for: preview, finalize draft, start queue, resume waiting"
rule:
  groups: [batches]
  when: { tools: [preview_queue, finalize_queue_draft, start_queue, resume_queue], codes: [] }
  level: text
  source: "tools/getting-started.md:21, tools/queues.md:12"
---
## Do
- Remember preview_queue creates nothing.
- Finalize a draft with finalize_queue_draft and start it with start_queue only when it should run.
- Resume a waiting batch with resume_queue.
## Why
- start_queue works only on a ready batch, and starting one the user did not ask for uses their phones.
