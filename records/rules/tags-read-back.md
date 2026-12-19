---
id: rules/tags-read-back
kind: rule
title: "Read tags back and tell the user in one line"
summary: "Read for: confirm tags, after tagging, tags saved, tell the user"
rule:
  groups: [tags, asking]
  when: { tools: [find_strategies, set_release_tags], codes: [] }
  level: text
  source: "build/tag-a-strategy.md:71"
---
## Do
- After set_release_tags, find the releaseId with find_strategies and confirm its tags.
- Tell the user one plain line, such as 'Tagged as: publishes a private TikTok video'.
## Don't
- Show tag field names to the user.
## Why
- Reading back proves search sees the tags; the user needs the meaning, not the fields.
