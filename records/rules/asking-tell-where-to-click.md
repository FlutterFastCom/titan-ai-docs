---
id: rules/asking-tell-where-to-click
kind: rule
title: "Tell the user exactly where to click for settings"
summary: "Read for: settings question, where is this setting, navigation, sign-in question"
rule:
  groups: [asking]
  when: { tools: [set_device_alias], codes: [] }
  level: text
  source: "explain/settings-and-navigation.md:12, explain/settings-and-navigation.md:51"
---
## Do
- For settings your tools cannot change, tell the user exactly where to click, using the app's own labels.
- Rename a phone yourself with set_device_alias; it is the one setting you can change.
## Why
- The user has to make those changes in the app, and exact labels get them there first time.
