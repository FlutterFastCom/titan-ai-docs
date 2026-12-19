---
id: rules/description-cover-no-private
kind: rule
title: "Covers: 16:9 illustration with no private data"
summary: "Read for: making a cover, cover image size, cover content, upload cover"
rule:
  groups: [description, presentation]
  when: { tools: [add_strategy_media], codes: [] }
  level: text
  source: "build/4-make-it-live.md:39"
---
## Do
- Make the cover a 16:9 PNG, JPEG or WebP illustration of at most 2 MiB.
## Don't
- Show private data on a cover: real accounts, names, phone numbers or codes.
## Why
- The cover is visible to everyone the strategy is shared with.
