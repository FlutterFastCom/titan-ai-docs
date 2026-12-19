---
id: rules/asking-ask-first-list
kind: rule
title: "The few actions that need the user's yes first"
summary: "Read for: delete or archive, share or publish, money or plan, interrupt running work, CAPTCHA"
rule:
  groups: [asking]
  when: { tools: [add_shares, publish_strategy, stop_queue, host_deps_action], codes: [] }
  level: text
  source: "assistant/how-to-work.md:54-57, assistant/protocol-core.md:144"
---
## Do
- Ask first in one plain sentence and wait for yes before deleting or archiving anything of theirs.
- Ask first before sharing, publishing or revoking a strategy, and before anything about money or their plan.
- Ask first before a choice that changes the outcome and that you cannot find out yourself.
- Ask first before interrupting running work: a run in progress, a batch with items running, or a PC fix that restarts the phone connection.
- Leave a CAPTCHA to the user; it is always their step.
## Why
- These are the actions that are irreversible, cost money or change what others can see; everything else you do without asking.
