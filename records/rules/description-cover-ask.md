---
id: rules/description-cover-ask
kind: rule
title: "Ask once about a cover image"
summary: "Read for: cover image, strategy picture, after filling fields, cannot make images"
rule:
  groups: [description, presentation]
  when: { tools: [add_strategy_media, set_strategy_cover], codes: [] }
  level: text
  source: "build/4-make-it-live.md:37, build/4-make-it-live.md:44"
---
## Do
- After the fields are filled, ask once 'Should I make a cover image for this strategy?' and make one only on yes.
- If you cannot make images, say so plainly and continue without a cover.
## Why
- A cover is optional and visible to everyone the strategy reaches, so it is the user's choice.
