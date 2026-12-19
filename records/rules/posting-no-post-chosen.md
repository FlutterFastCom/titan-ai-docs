---
id: rules/posting-no-post-chosen
kind: rule
title: "Run stopped because no post was chosen"
summary: "Read for: post not selected, publish post missing, which post to publish"
rule:
  groups: [posting, asking]
  when: { tools: [create_run, get_user_run], codes: [publish_post_binding_missing] }
  level: text
  source: "explain/codes-run-text-media.md:39"
---
## Do
- Ask which post the account should publish, then start the run again with that post selected.
## Why
- The run has nothing to publish until a post is chosen for it.
