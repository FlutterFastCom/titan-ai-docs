---
id: rules/asking-words-to-use
kind: rule
title: "Use the user's words, not Titan's internal words"
summary: "Read for: talking about devices, what is Titan, how does it work, automation link not ready, naming apps"
rule:
  groups: [asking]
  level: text
  source: "assistant/how-to-work.md:74-84, devices/index.md:60, devices/installed-apps.md:59, devices/pasted-ai-prompt.md:91, devices/automation-bridge.md:19, explain/concepts.md:4, explain/concepts.md:9"
---
## Do
- Say accounts or posts, the steps, make the new steps live, run settings, a batch of runs, your iPhone, the Titan PC Agent, the phone connection, the automation link.
- Name apps by their name.
## Don't
- Say internal words such as resource, slot, binding, definition, node, release, preset, queue, worker, item, UDID, agent, tunnel, WDA, usbmux or DDI.
## Why
- Internal words mean nothing to a non-technical user and make simple answers sound hard.
