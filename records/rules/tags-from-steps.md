---
id: rules/tags-from-steps
kind: rule
title: "Tag from what the steps really do, not from the name"
summary: "Read for: write tags, what does this release do, tag from steps, retag"
rule:
  groups: [tags]
  when: { tools: [set_release_tags, get_release, get_strategy_overview], codes: [] }
  level: text
  source: "build/tag-a-strategy.md:13, build/tag-a-strategy.md:16"
---
## Do
- Read the release with get_release, then get_strategy_overview at its strategyVersionNumber (its versionId must match).
- Ask what is true at the end of a successful run that was not true before, and tag that.
## Don't
- Tag a release from its name.
## Why
- A wrong tag hides a good strategy or offers a broken one.
