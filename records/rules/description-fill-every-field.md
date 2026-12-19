---
id: rules/description-fill-every-field
kind: rule
title: "Fill every presentation field before release"
summary: "Read for: before a release, presentation incomplete, empty description, release refused"
rule:
  groups: [description]
  when: { tools: [update_strategy_metadata, create_release, get_strategy_overview], codes: [strategy_presentation_incomplete] }
  level: refuse
  source: "build/4-make-it-live.md:13, build/4-make-it-live.md:32, explain/errors.md:61"
---
## Do
- Fill name, description, fullDescription and estimatedMinutes yourself before releasing, then read them back with get_strategy_overview.
- On strategy_presentation_incomplete, fill exactly the fields it names and send the same release again.
## Don't
- Release with an empty presentation field.
## Why
- The server refuses a release with missing presentation fields, and users need them to choose a strategy.
