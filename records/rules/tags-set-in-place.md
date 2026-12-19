---
id: rules/tags-set-in-place
kind: rule
title: "Change tags on the exact release, never by releasing again"
summary: "Read for: change tags, tags refused, fix tags, retag release"
rule:
  groups: [tags]
  when: { tools: [set_release_tags], codes: [] }
  level: refuse
  source: "build/tag-a-strategy.md:65"
---
## Do
- Call set_release_tags on the exact release; it replaces the tags at any time.
- On a refusal fix exactly the fields its issues name, then send again.
## Don't
- Make a new release only to change its tags.
- Send old-style actions or platform bodies.
## Why
- The server refuses old-style bodies and names each wrong field, so a targeted fix is all that is needed.
