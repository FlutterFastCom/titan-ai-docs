---
id: rules/posting-post-changed
kind: rule
title: "The chosen post changed or is gone"
summary: "Read for: post not found, post changed, new post version"
rule:
  groups: [posting, asking]
  when: { tools: [create_run, get_user_run], codes: [publish_post_not_found] }
  level: text
  source: "explain/codes-run-text-media.md:40"
---
## Do
- Ask whether to use the new version of the post, then pick a current post and run again.
## Why
- The run pointed at a post that no longer exists in that form, so the user must confirm what to publish.
