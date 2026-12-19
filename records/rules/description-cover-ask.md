---
id: rules/description-cover-ask
kind: rule
title: "Picture: a screenshot of its own passing run, user-approved"
summary: "Read for: cover, picture, image, screenshot, set_strategy_cover"
rule:
  groups: [description, presentation]
  when: { tools: [add_strategy_media, set_strategy_cover], codes: [] }
  check: { kind: requiredField, field: picture }
  level: text
  source: "build/4-make-it-live.md:37, build/4-make-it-live.md:44"
---
## Do
- After a test run passed, offer a screenshot of that run as the strategy's picture, and add it only once the user approves which one (add_strategy_media kind runScreenshot, then set_strategy_cover).
## Don't
- Use a screenshot that shows private data: accounts, names, phone numbers or codes.
## Why
- A picture of its own real run shows what the strategy does, costs no new storage, and is visible to everyone the strategy reaches, so the user approves it.
