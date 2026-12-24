---
id: rules/asking-share-confirm
kind: rule
title: "Confirm people and scope before sharing or publishing"
summary: "Read for: share a strategy, publish to everyone, share by nickname, share by email"
rule:
  groups: [asking]
  when: { tools: [list_shares, add_shares, publish_strategy], codes: [] }
  level: text
  source: "goals/share-a-strategy.md:15-20"
---
## Do
- Call list_shares first to see who already has access.
- Confirm 'Share <strategy> with these N people?' before add_shares.
- Before publish_strategy say 'Everyone on Titan will be able to run it and read its steps', offer run-only with the steps hidden, and send the choice as readable true or false.
- When you look a person up by nickname, confirm it is the right person before sharing by their User ID.
## Don't
- Share by email; it is not accepted.
## Why
- Sharing and publishing expose the user's work to others, so the user must see exactly who gets it.
