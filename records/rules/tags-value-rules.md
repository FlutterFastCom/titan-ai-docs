---
id: rules/tags-value-rules
kind: rule
title: "Pick the closest true tag value, never stretch one"
summary: "Read for: reel short story, install tags, editor handoff, warm-up tags, nothing fits"
rule:
  groups: [tags]
  when: { tools: [set_release_tags], codes: [] }
  level: text
  source: "build/tag-a-strategy.md:42, build/tag-a-strategy.md:43, build/tag-a-strategy.md:44, build/tag-a-strategy.md:45, build/tag-a-strategy.md:46"
---
## Do
- Tag a Reel, a Short or a Story as a surface, not a new word.
- Tag install or uninstall as the app service, action, and surface app, nothing else.
- Tag a hand-off of photos to an app editor as handoff_media on app_editor, not publish.
- Tag what a warm-up actually does (watch feed, like).
- When nothing fits, use the closest true clause and describe the rest in the description.
## Don't
- Invent a tag value or stretch one to fit.
## Why
- Search matches exact words, so an invented or stretched value hides the strategy or promises something it does not do.
