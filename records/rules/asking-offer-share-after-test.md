---
id: rules/asking-offer-share-after-test
kind: rule
title: "Offer sharing once, only after a passing test"
summary: "Read for: after a passing test, make it public, offer sharing, library availability"
rule:
  groups: [asking, build]
  when: { tools: [publish_strategy, set_reusable, set_release_readable, add_shares], codes: [] }
  level: text
  source: "build/4-make-it-live.md:57, build/4-make-it-live.md:65"
---
## Do
- After a test run passed without help, offer sharing once (default: others can run it, call it and see its steps).
- Say plainly 'This makes it available to everyone on Titan. Go ahead?' and act on a yes.
## Don't
- Offer sharing before such a test has passed.
## Why
- Only a strategy proven to work should reach other people, and sharing needs the user's yes.
