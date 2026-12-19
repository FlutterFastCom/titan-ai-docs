---
id: rules/tags-over-cap
kind: rule
title: "Over the tag cap, keep the first actions and say so"
summary: "Read for: too many actions, tag cap, tag limit, full description"
rule:
  groups: [tags, description]
  when: { tools: [get_tag_vocabulary], codes: [] }
  level: text
  source: "build/tag-a-strategy.md:38"
---
## Do
- When the actions exceed the cap from get_tag_vocabulary, keep the main job and the next ones in step order.
- Say in the full description that the tags list only the first actions.
## Why
- The cap is fixed by the server; the description tells readers the rest exists.
