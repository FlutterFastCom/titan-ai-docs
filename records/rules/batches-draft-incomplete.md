---
id: rules/batches-draft-incomplete
kind: rule
title: "Fill in what an incomplete draft lacks"
summary: "Read for: draft incomplete, cannot finalize, missing adapter"
rule:
  groups: [batches, diagnosis]
  when: { tools: [get_queue_draft, set_queue_draft_default, finalize_queue_draft], codes: [run_queue_draft_incomplete] }
  level: refuse
  source: "tools/recovery.md:29, explain/errors.md:49"
---
## Do
- On run_queue_draft_incomplete, inspect the pin, driver, items, phones, defaults and AI service.
- Set a missing llmAdapterId with set_queue_draft_default using your own adapter, re-read the revision, then finalize.
## Why
- Titan will not finalize a draft until every part a run needs is filled in.
