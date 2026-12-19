---
id: rules/devices-udid-not-rowid
kind: rule
title: "Pass the UDID to device tools, the row id only where asked"
summary: "Read for: deviceId, UDID, rowId, workerDeviceRowIds, device_not_found"
rule:
  groups: [devices]
  when: { tools: [list_devices, list_device_apps, preview_queue, get_device_screen, device_action], codes: [device_not_found] }
  level: refuse
  source: "devices/index.md:20, devices/installed-apps.md:17, devices/installed-apps.md:54, devices/pasted-ai-prompt.md:36, assistant/protocol-core.md:150, goals/run-at-scale.md:19-20"
---
## Do
- Pass the phone's UDID (deviceId), copied from list_devices, to device tools.
- Pass the numeric rowId only where a tool asks for it, such as workerDeviceRowIds.
## Don't
- Do not swap the UDID and the row id.
## Why
- A swapped id is refused with device_not_found or points at the wrong phone.
