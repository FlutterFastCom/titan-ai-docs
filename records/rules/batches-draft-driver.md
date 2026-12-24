---
id: rules/batches-draft-driver
kind: rule
title: "Give a draft a valid driver selector"
summary: "Read for: draft driver, selector, queueArgument, typed text"
rule:
  groups: [batches]
  when: { tools: [create_queue_draft, create_and_start_queue], codes: [] }
  level: text
  source: "goals/run-at-scale.md:107-109"
---
## Do
- Give a draft driver.selector, copied only from queueArgument.selector.
- Make the draft driver a picked row or a saved resource.
- For a driver of typed text, use create_and_start_queue instead.
## Don't
- Pass a path as the selector.
## Why
- A draft can only be driven by stored records; a hand-made selector is refused.
