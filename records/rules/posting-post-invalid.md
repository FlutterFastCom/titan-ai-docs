---
id: rules/posting-post-invalid
kind: rule
title: "The post isn't ready to publish"
summary: "Read for: post invalid, photos missing, too many photos"
rule:
  groups: [posting]
  when: { tools: [write_resources, get_user_run], codes: [publish_post_invalid] }
  level: text
  source: "explain/errors.md:43"
---
## Do
- Tell the user the post isn't ready: photos are missing or there are too many.
- Fix the post per the import posts page: 1 to 9 items, each from the media library.
## Why
- Native posting only admits posts of 1 to 9 usable items.
