---
id: rules/devices-reinstall-packaged
kind: rule
title: "Reinstall the PC Agent for packaged parts"
summary: "Read for: wintun, asset_missing, invalid_install_location, manual_fallback, unsupported_on_host"
rule:
  groups: [devices]
  when: { tools: [get_host_deps], codes: [asset_missing, invalid_install_location, manual_fallback, unsupported_on_host] }
  level: text
  source: "devices/host-deps.md:32, devices/host-deps.md:39, devices/pasted-ai-prompt.md:69, devices/pasted-ai-prompt.md:71, devices/pasted-ai-prompt.md:75"
---
## Do
- Reinstall the PC Agent (devices/agent-update) for wintun, asset_missing, invalid_install_location, manual_fallback or unsupported_on_host.
- On Linux there is no installer: say so and stop.
## Why
- These parts ship inside the installer and only a reinstall puts them back.
