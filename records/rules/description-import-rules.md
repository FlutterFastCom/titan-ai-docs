---
id: rules/description-import-rules
kind: rule
title: "How to split imported descriptions"
summary: "Read for: import descriptions, list of captions, duplicate rows, empty rows"
rule:
  groups: [description]
  when: { tools: [write_resources], codes: [] }
  level: text
  source: "import/descriptions.md:13-17"
---
## Do
- Treat one row, line or paragraph as one description; ask once if the split is unclear.
- Skip empty rows and trim only the ends of each text.
- Keep duplicates, but mention them to the user.
## Why
- The user's text is their content; changing it beyond trimming loses what they wrote.
