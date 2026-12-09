---
id: devices/phone-not-detected
kind: case
title: "The phone is not detected"
summary: "Read for: phone not showing, phone not found, not detected, missing phone, usb"
tools: ["get_host_deps", "list_devices", "device_detail"]
links: ["devices/agent-update", "devices/collect-logs", "devices/connect-a-phone", "devices/fix-on-the-pc", "devices/offline-or-flapping", "devices/usb-service-windows"]
outcome: procedure
first_step: "First make sure the PC Agent itself is connected with a fresh report (get_host_deps, list_devices). If it is not, go to devices/offline-or-flapping: a missing phone is often a missing agent."
---
# The phone is not detected

First make sure the PC Agent itself is connected with a fresh report (`get_host_deps`, `list_devices`). If it is not,
go to `devices/offline-or-flapping` — a missing phone is often a missing agent. The shared rules F1–F8 for running the
checks below yourself are in `devices/fix-on-the-pc`.

A plugged-in phone is never added by itself: it appears in the phone list only after the user adds it through **Add
phone** in the web app, and a phone removed with **Forget phone** has left the list. That is the user's step
(`devices/connect-a-phone`): ask first, "In Titan, open **Devices** and click **Add phone**. Is your iPhone listed under
**Available on this computer**?" If it is, add it as in `devices/connect-a-phone` part 3 (it sends the phone for
review, so get a yes first). If it is listed but joining is refused, use that refusal before any cable troubleshooting or
a repeated Connect: `device_candidate_unavailable` (the candidate disappeared), `agent_update_required` (the PC Agent
needs an update: `devices/agent-update`) or `device_trust_required` (the first trust handshake did not establish trust).
Only if it is not listed there, continue below.

1. **Cable and phone.** With a terminal on that PC (F3), check the USB first:
   - Windows: `Get-PnpDevice -PresentOnly | Where-Object InstanceId -Match '^USB\\VID_05AC'`
   - macOS: `system_profiler SPUSBDataType`
   - Linux: `lsusb -d 05ac:`

   No Apple device listed → **User:** "Unlock the iPhone and plug it straight into the computer with a USB data cable.
   If it asks to Trust, tap Trust. Try a different cable and a different USB port." A cable that charges may still not
   carry data. Without a terminal, ask for the same steps and read `device_detail` after each.
2. **Apple device present, phone still not detected:**
   - **Windows:** `devices/usb-service-windows`.
   - **Linux:** `sudo -n systemctl restart usbmuxd.service` through F5, after the running-work check (F6) — run it when
     the `usbmux` row of `get_host_deps` is not ok or the phone is missing — then ask the user to replug the unlocked
     phone.
   - **macOS:** ask the user to keep the phone plugged in and unlocked; there is no supported mux fix, so go to
     `devices/collect-logs`.
3. **You:** read again after every step; stop as soon as the phone appears and continue from its next missing stage.
   Still not there on Windows or Linux after two rounds → `devices/collect-logs`.

Do not restart the tunnel for this problem — the tunnel only matters once the phone is detected. Do not suggest "Reset
Location & Privacy" on the phone as a routine step.
