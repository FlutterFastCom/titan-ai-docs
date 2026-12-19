---
id: rules/devices-foreign-port-holder
kind: rule
title: "A foreign program on Titan's port is the user's call"
summary: "Read for: port occupied, port 9001, port 49151, tunneld owner"
rule:
  groups: [devices, asking]
  when: { tools: [get_host_deps], codes: [port_occupied_unhealthy] }
  level: text
  source: "cases/host-deps.md:86, cases/host-deps.md:88, cases/tunnel.md:90, cases/tunnel.md:91, cases/tunnel.md:93, cases/pc-and-ai-client.md:46, cases/pc-and-ai-client.md:47, cases/pc-and-ai-client.md:49"
---
## Do
- Read only who owns the port (9001 or 49151) and tell the user which program, by name and pid, holds it.
## Don't
- Start, stop or replace a program that is not Titan's yourself.
## Why
- The program belongs to the user; the user or their manager decides about it.
