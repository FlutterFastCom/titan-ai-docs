---
id: rules/diagnosis-version-compare
kind: rule
title: "For undescribed behaviour, compare service and guide versions"
summary: "Read for: guide out of date, not in the guide, unexpected behaviour, service version"
rule:
  groups: [diagnosis]
  when: { tools: [read_titan_guide], codes: [] }
  level: text
  source: "explain/settings-and-navigation.md:106, explain/settings-and-navigation.md:107"
---
## Do
- When the user reports something this guide does not describe, compare the service version in Settings → System with the guide page's version.
## Why
- A newer service may behave differently from an older page; the versions show whether the guide is the thing out of date.
