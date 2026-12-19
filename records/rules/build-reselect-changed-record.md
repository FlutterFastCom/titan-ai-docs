---
id: rules/build-reselect-changed-record
kind: rule
title: "Re-pick a changed or removed record and start again"
summary: "Read for: record changed, resource not found, revision conflict, schema mismatch"
rule:
  groups: [build, accounts]
  when: { tools: [list_resources], codes: [resource_type_not_installed, resource_schema_version_mismatch, resource_row_revision_conflict, resource_row_not_found] }
  level: text
  source: "explain/codes-run-tools.md:19, explain/codes-batch-drafts.md:31, explain/errors.md:35"
---
## Do
- Re-read the records with list_resources, pick the current one and start again.
- Tell the user that account or post changed or was removed.
## Why
- The record the run or batch pointed at no longer matches what is saved.
