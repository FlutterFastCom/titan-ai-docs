---
id: rules/asking-wda-build-manager
kind: rule
title: "When an automation link build problem goes to the manager"
summary: "Read for: automation link build missing, download expired, verification failed, install failed, still stuck"
rule:
  groups: [asking, devices]
  level: text
  source: "cases/wda.md:73, cases/wda.md:82, cases/wda.md:92, cases/wda.md:138, cases/wda.md:147, cases/wda.md:156"
---
## Do
- Ask the user's manager when the build is still missing after 5 minutes.
- Ask the manager when the download stays expired or unavailable for 5 minutes with a fresh report and a working network.
- Ask the manager when verification failed, or the link is still stuck on the newest PC Agent.
## Why
- These states need a fix on Titan's side; waiting or retrying more will not clear them.
