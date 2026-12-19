---
id: rules/asking-share-userid-ok
kind: rule
title: "Asking for a User ID to share is fine"
summary: "Read for: share a strategy, who to share with, User ID, share with a person"
rule:
  groups: [asking]
  when: { tools: [add_shares], codes: [] }
  level: text
  source: "assistant/how-to-work.md:20-22"
---
## Do
- Ask for the other person's User ID (they find it in Settings → User, card Account) when the user wants to share a strategy with them.
## Why
- Sharing needs that ID and only the other person can see it, so asking for it is the one allowed exception to hiding IDs.
