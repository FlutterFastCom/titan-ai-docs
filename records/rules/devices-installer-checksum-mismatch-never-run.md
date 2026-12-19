---
id: rules/devices-installer-checksum-mismatch-never-run
kind: rule
title: "Never run an installer whose size or SHA-256 mismatches"
summary: "Read for: installer checksum, download mismatch, sha256 mismatch"
rule:
  groups: [devices, secrets]
  level: text
  source: "devices/agent-update.md:70, devices/agent-diagnostics.md:69"
---
## Do
- On a size or SHA-256 mismatch delete the file and download once more.
- A second mismatch: delete it, never run it, and build the Desktop log zip.
## Don't
- Accept or run a file that failed the check.
## Why
- A mismatched installer may be damaged or tampered with, and it runs with administrator rights.
