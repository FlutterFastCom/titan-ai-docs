---
id: rules/tags-clause-order
kind: rule
title: "Put the main job first, then every action in step order"
summary: "Read for: order of tags, outcome clauses, main job, tag sub-strategies"
rule:
  groups: [tags]
  when: { tools: [set_release_tags], codes: [] }
  level: text
  source: "build/tag-a-strategy.md:32"
---
## Do
- Write the main job as the first clause, then every other action in step order.
- Count a called strategy by what its own steps do, and include actions undone later (log in before an uninstall).
- Write each clause once, at its first place.
## Don't
- Tag pure navigation (opening an app or a screen on the way) as an action.
## Why
- A fixed order means the same steps always get the same tags, and two strategies that differ by one step differ in tags.
