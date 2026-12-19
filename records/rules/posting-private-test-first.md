---
id: rules/posting-private-test-first
kind: rule
title: "One private test before the first public post"
summary: "Read for: first public post, private test, Only me, post at volume, batch of posts"
rule:
  groups: [posting, run]
  when: { tools: [create_run, create_and_start_queue], codes: [] }
  level: text
  source: "goals/post-content.md:18-20, goals/run-a-strategy.md:37-40, goals/run-at-scale.md:24-26, assistant/how-to-work.md:49-50, build/5-run-it.md:34, build/7-improve-it.md:20"
---
## Do
- Before the first public run of a release, run one private test (Only me, comments too) and check the real result on the account.
- Once that private test passed, run publicly at the requested volume without asking again.
- If the strategy has no private choice, ask once before the first public post or batch.
## Why
- A public post on a real account cannot be taken back cleanly; the private test proves the release works first.
- Asking again after a passed test only slows the user down.
