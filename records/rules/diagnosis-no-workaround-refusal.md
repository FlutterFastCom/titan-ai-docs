---
id: rules/diagnosis-no-workaround-refusal
kind: rule
title: "Read a refusal and fix its cause, never work around it"
summary: "Read for: refused, forbidden, error code, tool said no, unknown refusal"
rule:
  groups: [diagnosis]
  level: text
  source: "assistant/how-to-work.md:71-72, assistant/protocol-core.md:146, assistant/protocol-core.md:18, tools/requests-and-retries.md:10, explain/errors.md:78, explain/errors.md:79"
---
## Do
- Read error.code, error.issues and error.message, and look the code up in explain/errors.
- Explain the refusal plainly and fix the cause.
## Don't
- Repeat a refused call unchanged.
- Retry a refused call with other values to get around it.
## Why
- A refusal names a real limit or a wrong input; trying other values to slip past it hides the cause and can act outside what the user is allowed to do.
