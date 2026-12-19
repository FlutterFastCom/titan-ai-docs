---
id: rules/build-save-whole-tree
kind: rule
title: "Save the whole definition tree with the current versionId"
summary: "Read for: save definition, expectedVersionId, definition version, first save"
rule:
  groups: [build]
  when: { tools: [save_definition, get_definition], codes: [] }
  level: text
  source: "build/3-steps.md:13, build/3-steps.md:22, tools/recovery.md:25"
---
## Do
- Call save_definition with the WHOLE tree every time.
- Use expectedVersionId null only for the first save; afterwards the exact current versionId from get_definition.
## Why
- A save replaces the tree, and a wrong version ID is refused as a conflict.
