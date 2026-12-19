---
id: rules/asking-unshare-public
kind: rule
title: "Removing a share does not unpublish"
summary: "Read for: remove access, unshare a public strategy, stop sharing, unpublish"
rule:
  groups: [asking]
  when: { tools: [remove_shares, unpublish_strategy], codes: [] }
  level: text
  source: "goals/share-a-strategy.md:20"
---
## Do
- On a public strategy, also call unpublish_strategy when the user wants all that access gone; remove_shares removes only the named share.
## Why
- A published strategy stays open to everyone on Titan even after one share is removed.
