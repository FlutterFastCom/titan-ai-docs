---
id: rules/devices-mac-no-typed-installs
kind: rule
title: "On a Mac, reinstall from the package instead of typed installs"
summary: "Read for: macOS rows missing, pmd3 missing on Mac, pkg install failed, sealed verify failed"
rule:
  groups: [devices]
  when: { tools: [host_deps_action, get_host_deps], codes: [] }
  level: text
  source: "cases/agent-install-and-update.md:46, cases/agent-install-and-update.md:47, cases/host-deps.md:59, cases/agent-install-and-update.md:66, cases/agent-install-and-update.md:67"
---
## Do
- After the running-work check, reinstall from the verified package (G1).
## Don't
- Use host_deps_action installs or row Install buttons on a Mac for pmd3 or sidecar.
## Why
- The agent refuses typed pmd3 and sidecar installs on macOS.
