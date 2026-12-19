---
id: rules/batches-draft-start-only-if-wanted
kind: rule
title: "Start a draft only when the user asked for that batch"
summary: "Read for: still a draft, live action on draft, finish and start"
rule:
  groups: [batches]
  level: text
  source: "explain/codes-batch-live.md:19"
---
## Do
- Edit the draft.
- A draft for a batch the user asked for: finish and start it without asking, once a single test run passed.
- A draft you made unprompted, or one the user never asked to run: do not start it; say it is ready and what it would do.
## Why
- Live-batch actions do not apply to a draft, and starting it puts the user's phones to work; the user's request for the batch is the yes.
