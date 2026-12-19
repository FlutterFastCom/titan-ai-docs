---
id: rules/asking-cause-plain-not-certain
kind: rule
title: "Report agent cause labels as likely, not certain"
summary: "Read for: agent diagnostics, cause label, why it failed, root cause"
rule:
  groups: [asking, diagnosis]
  when: { tools: [list_agent_diagnostics], codes: [] }
  level: text
  source: "devices/agent-diagnostics.md:51"
---
## Do
- Report the PC Agent's cause labels in plain words.
## Don't
- Present a cause label as a certain root cause.
## Why
- The agent's classifier gives a best guess; stating it as fact can send the user the wrong way.
