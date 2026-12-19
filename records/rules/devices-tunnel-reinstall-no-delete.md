---
id: rules/devices-tunnel-reinstall-no-delete
kind: rule
title: "Tunnel never starts after update: reinstall once"
summary: "Read for: task result 96, task result 93, tunneld listening fail"
rule:
  groups: [devices]
  when: { tools: [get_host_deps], codes: [] }
  level: text
  source: "cases/tunnel.md:80, cases/tunnel.md:81"
---
## Do
- Read only the tunnel task's last result, then reinstall once with the verified installer (it keeps the pairing).
## Don't
- Delete files or run the bundled Python.
## Why
- The sealed runtime was changed; deleting or hand-running it damages it further.
