---
id: rules/accounts-import-file-flow
kind: rule
title: "Import a file in checked steps"
summary: "Read for: import a file, spreadsheet, CSV, upload accounts"
rule:
  groups: [accounts, description]
  when: { tools: [list_resource_types, get_resource_type, list_resources, write_resources], codes: [] }
  level: text
  source: "import/import-a-file.md:12-32, build/1-content.md:12"
---
## Do
- Read the file yourself and ask one question only if its type is unclear.
- Validate against get_resource_type's schema and writeGuidance, and check list_resources for duplicates.
- Show a plain preview of at most 3 example rows and ask once, then write at most 100 rows per write with new keys and ids, and report.
## Why
- A wrong mapping saved in bulk is far harder to undo than one preview.
