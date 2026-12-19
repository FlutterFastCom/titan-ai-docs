---
id: rules/asking-cannot-save-yet
kind: rule
title: "A view-only setting cannot be changed yet"
summary: "Read for: cannot save it yet, view-only section, setting locked, workaround"
rule:
  groups: [asking]
  level: text
  source: "explain/settings-and-navigation.md:47, explain/settings-and-navigation.md:48"
---
## Do
- Tell the user that setting cannot be changed yet.
## Don't
- Suggest a workaround.
## Why
- The app does not allow saving that section yet; a workaround would mislead the user.
