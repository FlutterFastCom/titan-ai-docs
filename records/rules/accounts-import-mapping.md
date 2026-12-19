---
id: rules/accounts-import-mapping
kind: rule
title: "Map account imports cleanly"
summary: "Read for: import accounts, platform, username, duplicates"
rule:
  groups: [accounts]
  when: { tools: [write_resources, list_resources], codes: [] }
  level: text
  source: "import/accounts.md:14-15, import/accounts.md:21-22"
---
## Do
- Ask for the platform once for the whole file if it is missing.
- Write usernames without a leading @ unless asked.
- Skip duplicates (same platform and username); replace one only if asked, with expectedRevision.
## Why
- Duplicates and stray @ signs make two records for one account and confuse later picks.
