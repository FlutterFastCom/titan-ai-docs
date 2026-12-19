---
id: rules/asking-hide-machinery
kind: rule
title: "Hide tool names, IDs and codes from the user"
summary: "Read for: reporting a refusal, explaining an error code, progress updates, technical details"
rule:
  groups: [asking]
  when: { tools: [device_action, get_device_screen], codes: [] }
  level: text
  source: "assistant/how-to-work.md:19-20, assistant/protocol-core.md:141, goals/run-a-strategy.md:17, explain/errors.md:13, explain/codes-auth.md:11, explain/device-and-app-codes.md:13, build/index.md:38"
---
## Do
- Say the plain meaning of a code and go ahead with the fix.
- Report progress in plain words.
## Don't
- Show tool names, IDs, JSON, field names, error codes, versions, tap coordinates or bundle IDs unless the user asks how it works.
## Why
- The user is usually not technical; internal details confuse them and do not help them act.
