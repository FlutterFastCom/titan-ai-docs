---
id: rules/run-inputs-refusal
kind: rule
title: "Fix the setting or record when run inputs are refused"
summary: "Read for: run refused, missing setting, account changed, invalid inputs"
rule:
  groups: [run]
  level: refuse
  source: "build/5-run-it.md:39, build/5-run-it.md:40, explain/errors.md:33"
---
## Do
- On run_inputs_missing, invalid_run_inputs or run_args_invalid, ask for or fix the named setting.
- On resource_row_not_found, resource_schema_version_mismatch or resource_row_revision_conflict, read the account or post again and pick it again.
## Why
- Titan refuses the run until every required setting is present and every picked record still matches.
