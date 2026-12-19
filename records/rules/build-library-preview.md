---
id: rules/build-library-preview
kind: rule
title: "Preview a library submission and fix every error item"
summary: "Read for: preview authoring, library errors, release has no claims, languages unproven"
rule:
  groups: [build, asking]
  when: { tools: [preview_authoring], codes: [release_has_no_claims, primary_outcome_unclaimed, languages_unproven] }
  level: warn
  source: "build/8-enter-the-library.md:31"
---
## Do
- Run preview_authoring before submitting and fix every error item.
- Leave a warning only after telling the user if it limits who finds the strategy.
## Why
- The preview shows what the submission would be refused for, without submitting.
