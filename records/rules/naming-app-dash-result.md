---
id: rules/naming-app-dash-result
kind: rule
title: "Title a strategy as app — result"
summary: "Read for: naming a strategy, strategy title, rename a strategy, create a strategy"
rule:
  groups: [naming, presentation]
  when: { tools: [create_strategy, update_strategy_metadata], codes: [] }
  check: { kind: maxLength, field: title, max: 60 }
  level: text
  source: "build/4-make-it-live.md:18"
---
## Do
- Title a strategy as '<App or iPhone> — <what it does>'.
- Add a condition to the title only when it changes the result.
- Keep the title at 60 characters or fewer.
## Why
- Users search and pick by app and outcome; a consistent title shape makes strategies easy to find.
