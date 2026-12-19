---
id: rules/tags-vocabulary-first
kind: rule
title: "Read the tag vocabulary before writing tags"
summary: "Read for: tag words, allowed tag values, clause cap, write tags"
rule:
  groups: [tags]
  when: { tools: [get_tag_vocabulary, set_release_tags], codes: [] }
  level: text
  source: "build/tag-a-strategy.md:22"
---
## Do
- Call get_tag_vocabulary before writing tags and take every action, surface, format and audience from it.
## Don't
- Use a tag word the vocabulary does not list.
## Why
- The vocabulary is the same list the server checks tags against, so other words are refused.
