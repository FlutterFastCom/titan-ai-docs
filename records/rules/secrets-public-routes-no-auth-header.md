---
id: rules/secrets-public-routes-no-auth-header
kind: rule
title: "Download agent release and collector without your key"
summary: "Read for: agent release record, download log collector, public route, authorization header"
rule:
  groups: [secrets, devices]
  level: text
  source: "devices/agent-update.md:52, devices/collect-logs.md:44"
---
## Do
- Read the agent release record and download the log collector from the Titan server your tools use, with no Authorization header.
## Why
- Those routes are public; sending the key there exposes it for nothing.
