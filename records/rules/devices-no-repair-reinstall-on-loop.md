---
id: rules/devices-no-repair-reinstall-on-loop
kind: rule
title: "No re-pair or reinstall for an update connect loop"
summary: "Read for: connect loop after update, wda installing for hours, re-pair"
rule:
  groups: [devices]
  level: text
  source: "cases/agent-connection.md:151, cases/agent-connection.md:152, cases/wda.md:146"
---
## Do
- Tell the user to report the loop or the stuck install to their manager.
## Don't
- Re-pair or reinstall for a post-update connect loop or an automation link stuck installing.
## Why
- The cause is not on that PC; re-pairing cuts the connection and changes nothing.
