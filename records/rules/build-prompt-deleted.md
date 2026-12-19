---
id: rules/build-prompt-deleted
kind: rule
title: "Saved prompt deleted: pick another, ask which"
summary: "Read for: prompt not found, template deleted, text template"
rule:
  groups: [build, asking]
  level: text
  source: "explain/codes-run-text-media.md:20"
---
## Do
- In your own strategy, pick an existing saved prompt for the step.
- Ask the user which text template it should use instead.
## Why
- The saved prompt the step used no longer exists, and only the user knows which template they want.
