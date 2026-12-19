---
id: rules/tags-tag-every-release
kind: rule
title: "Tag every release yourself, without asking"
summary: "Read for: after a release, tag a strategy, release has no tags, retag"
rule:
  groups: [tags, build, presentation]
  when: { tools: [create_release, set_release_tags], codes: [] }
  check: { kind: requiredField, field: tags }
  level: text
  source: "assistant/protocol-core.md:144, build/4-make-it-live.md:51, build/index.md:36, build/tag-a-strategy.md:11, build/7-improve-it.md:16"
---
## Do
- Tag the release right after every release you make, following build/tag-a-strategy.
- Tag when the user asks, and when you notice a release you work with has no tags.
## Don't
- Ask the user whether to tag a release.
## Why
- Tags tell search what a release delivers; an untagged release is hidden from tag searches.
