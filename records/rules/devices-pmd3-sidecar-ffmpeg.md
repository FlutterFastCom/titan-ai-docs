---
id: rules/devices-pmd3-sidecar-ffmpeg
kind: rule
title: "Fix pmd3, sidecar or ffmpeg rows by install, then reinstall"
summary: "Read for: pmd3 row, sidecar_deps row, ffmpeg row, PC system broken"
rule:
  groups: [devices]
  when: { tools: [host_deps_action, get_host_deps], codes: [] }
  level: text
  source: "devices/host-deps.md:25"
---
## Do
- Use host_deps_action install for the pmd3, sidecar_deps or ffmpeg row.
- If still broken or refused: on macOS, and on Windows for pmd3 or sidecar_deps, reinstall the PC Agent (devices/agent-update).
- On Windows ffmpeg run the row's install command (F5); on Linux run only a command the row lists.
## Why
- The typed install is the supported fix; the reinstall restores files the install cannot.
