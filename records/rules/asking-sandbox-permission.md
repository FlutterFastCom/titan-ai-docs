---
id: rules/asking-sandbox-permission
kind: rule
title: "Recognise the AI client's sandbox blocking commands"
summary: "Read for: network address is invalid, CIM resource not available, os error 5, command blocked by client"
rule:
  groups: [asking, diagnosis]
  level: text
  source: "cases/pc-and-ai-client.md:56, cases/pc-and-ai-client.md:57, cases/pc-and-ai-client.md:58, cases/pc-and-ai-client.md:59"
---
## Do
- Recognise the client-sandbox signature and tell the user once in plain words to allow commands or switch to full access.
- Or give the one exact line for the user to run, and continue with typed tools.
## Don't
- Retry the same command, or read the error as a Titan or PC fault.
## Why
- These errors come from your own client's sandbox, not from the PC; retrying cannot get past it.
