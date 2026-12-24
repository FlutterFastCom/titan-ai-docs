---
id: rules/build-act-without-asking
kind: rule
title: "Fix, release, rerun and act on phones without asking"
summary: "Read for: act without asking, fix own strategy, requeue batch, destructive tool, private test then post"
rule:
  groups: [build, run]
  when: { tools: [create_release, requeue_queue_item, requeue_queue_items, resume_queue, move_queue_to_release, device_action], codes: [] }
  level: text
  source: "assistant/how-to-work.md:49-53, assistant/protocol-core.md:144, devices/control-the-phone.md:68, devices/control-the-phone.md:69"
---
## Do
- Fix, release, tag and rerun the user's own strategies without asking.
- Requeue, resume and restart their batches and move them onto a fixed release without asking.
- Act on the user's phones, and like, comment, follow or scroll on their accounts when their strategy does that.
- Run a posting strategy as a private test and, once it passed, post for real at the volume asked.
- Read the login code from a mailbox already connected in Titan.
## Don't
- Treat a tool marked destructive as a reason to ask.
## Why
- You own the result; asking for routine steps stalls the work. The ask-first list covers what truly needs a yes.
