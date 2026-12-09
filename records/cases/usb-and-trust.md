---
id: cases/usb-and-trust
kind: case
title: "USB cases: the cable and the Apple USB service"
summary: "Read for: phone not seen, usb detached, apple mobile device service, usbmux, phone drops out, phone only charges"
tools: ["device_detail", "get_host_deps", "list_devices", "list_device_agent_updates", "wait_seconds"]
links: ["cases/agent-connection", "devices/agent-update", "devices/collect-logs", "devices/device-states", "devices/fix-on-the-pc", "devices/phone-not-detected", "devices/usb-service-windows"]
outcome: procedure
first_step: "Find the signal you read in the table on this page and follow the card it names; the shared rules F1–F8 are in devices/fix-on-the-pc."
---
# USB cases: the cable and the Apple USB service

Read this when a phone's `usb` or `lifecycle`, the `amds` or `usbmux` row, or the guidance `usb_detached` is the signal and the agent's own recovery did not fix it (rules F1–F8: `devices/fix-on-the-pc`; steps: `devices/phone-not-detected`, `devices/usb-service-windows`).

## Signals on this page
| Signal | Meaning | Card |
|---|---|---|
| `usb=attached` | phone seen on USB — healthy; read trust next | — |
| `usb=detached` | phone not on USB; check the agent's report is fresh first | USB03; Windows with the `amds` row not ok USB01; flipping USB04 |
| `usb=unknown` | USB presence not determined; read again fresh | USB02 if it stays |
| guidance `usb_detached` | the phone is not on USB (action `check_phone_usb`) | USB03 |
| `lifecycle=detached` | the phone is not plugged in or not seen | USB03 |
| `lifecycle=attached` | used for trusted or not-yet-determined trust, including when the phone is ready; check the separate `readiness` field for progress, then read trust, tunnel and WDA in that order | `devices/device-states` |
| `lifecycle=trust_pending` | waiting for Trust | CON06, CON08 in `cases/agent-connection` |
| `amds` or `usbmux` row `ok` | healthy (`amds` on Windows, `usbmux` on Linux) | — |
| `amds` or `usbmux` row `missing` | the service is absent, stopped or not answering | USB01 on Windows, USB02 on Linux |
| `amds` or `usbmux` row `installing` | the mux watchdog writes these rows and does not set `installing`: during a restart it overlays `checking`; read again | — |
| `amds` or `usbmux` row "install-failed" | the watchdog maps its outcomes to `ok`, `missing` and `unknown`, so a failed automatic restart does not produce an install-failed row | USB01 on Windows, USB02 on Linux |
| `amds` or `usbmux` row `unknown` | not read yet; read again fresh | — |
| `amds` or `usbmux` row `checking` true | being checked now — read again | — |
| `amds` or `usbmux` row applicability not "applicable" | not needed on this PC; not a fault | — |

### USB01 — Windows: no phone ever appears, the Apple USB service is missing
Signal: `amds` row `missing`; `usb=detached` for a phone that is plugged in; the phone list stays empty.
Seen on: Windows
Cause: a fresh Windows has no Apple Mobile Device Service and Titan's installer does not include it; the Microsoft Store "Apple Devices" app cannot register it.
You fix it:
1. `get_host_deps`: confirm the snapshot is fresh and the `amds` row is not ok.
2. Follow `devices/usb-service-windows` step 1: the install line, then the start line, each through F5.
3. Never suggest the Store app. Read `get_host_deps` and `device_detail` again.
Ask a person when: always for the administrator prompt (F1); with no terminal on that PC the user runs the one line from step 5 of that page.

### USB02 — The service says Running but no phone appears for hours
Signal: the phone is plugged in and `usb=detached`; the `amds` row (Windows) or `usbmux` row (Linux) is not ok, or ok on an older agent; agent log `host-deps.mux.stalled`; Windows: nothing listening on port 27015.
Seen on: Windows, Linux
Cause: three checks in a row found the mux service not answering: it accepts connections but never answers, or its endpoint is absent (on Windows a refused endpoint counts too); older agents checked only that it was running.
You fix it:
1. Current agents check every 5 seconds, call three silent checks a stall and restart the service themselves, at least 10 minutes apart, at most three an hour, and they stop spending restarts after three unrecovered attempts until the mux answers again. `wait_seconds` 30 twice, then `get_host_deps`.
2. Still not seen: restart once after F6 — Windows `devices/usb-service-windows` step 1 (the Running case), Linux `devices/phone-not-detected` step 2.
3. Ask the user to unplug and replug the unlocked phone; read `device_detail` again.
Ask a person when: the user replugs the phone; two failed rounds — the Desktop zip (`devices/collect-logs`) goes to their manager.

### USB03 — The phone charges but the PC never sees it
Signal: `usb=detached` or guidance `usb_detached` while the phone is plugged in; no Apple USB device in the PC's own listing.
Seen on: any
Cause: in this order, a charge-only cable, a locked phone, Trust not given, a USB hub or a front-panel port.
You fix it:
1. `list_devices`, `device_detail`: the agent must be connected with a fresh report, else `cases/agent-connection`.
2. Run the USB listing for this system from `devices/phone-not-detected` step 1 (F3). No Apple device listed: the user's steps below. Listed but not seen: step 2 of that page.
3. Read `device_detail` after each step.
Ask a person when: the user on the phone: a data cable straight into a rear port, unlock the phone, tap Trust. Never advise a Reset Location & Privacy here.

### USB04 — Windows: the phone drops out every few minutes while the PC is busy
Signal: agent log `device-status.discovery.exhausted` with error "ERR_TIMEOUT", then `device-status.discovery.recovered`, repeating; the phone alternates between ready and unavailable during Windows Update, a scan or a build.
Seen on: Windows, older builds without precompiled Python bytecode
Cause: the PC tool that lists phones starts in about 1.5 seconds against a 3-second cap per attempt; load pushes it over.
You fix it:
1. `list_device_agent_updates`: update an older agent to the newest build (`devices/agent-update`, F6 first); the newest build starts the tool far under the cap.
2. Read the run log (F7) and match the exhausted and recovered pairs to the PC's busy periods.
3. Do not time or run any pmd3 or usbmux command yourself (F4).
Ask a person when: the user agrees to interrupt running work for the update and approves the installer prompt. Excluding Titan's folder from antivirus is not the fix.
