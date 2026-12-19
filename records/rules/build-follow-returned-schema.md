---
id: rules/build-follow-returned-schema
kind: rule
title: "Write rows from the returned schema and its writeGuidance"
summary: "Read for: write resources, resource schema, writeGuidance, resource type"
rule:
  groups: [build]
  when: { tools: [get_resource_type, get_resource_type_version, write_resources], codes: [] }
  level: text
  source: "build/1-content.md:17, tools/resource-types.md:10"
---
## Do
- Read get_resource_type for the exact schema pin and follow its writeGuidance before writing.
## Don't
- Rely on the summary table or the schema alone.
## Why
- A row can match the schema and still be refused by rules only writeGuidance shows.
