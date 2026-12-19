---
id: rules/diagnosis-import-retry-same-key
kind: rule
title: "Retry a lost import with the same batch and the same key"
summary: "Read for: import timeout, resource_timeout, no answer import, duplicate rows, request key"
rule:
  groups: [diagnosis]
  when: { tools: [write_resources], codes: [resource_timeout, bulk_conflict] }
  level: refuse
  source: "import/import-a-file.md:35-36, build/1-content.md:40, tools/resource-types.md:10, tools/requests-and-retries.md:10, explain/errors.md:58"
---
## Do
- On no answer or resource_timeout, send the same batch with the same key.
## Don't
- Use a new key for a batch whose result is unknown.
## Why
- The same key lets Titan return the first result instead of saving the rows twice; a new key creates duplicates.
