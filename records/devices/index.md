---
id: devices/index
kind: reference
title: "Phone problems — find the right page"
summary: "Read for: phone problem, device not working, phone offline, connection problem, device not ready"
tools: ["get_phone_verdicts", "list_devices", "device_detail", "get_device_summary", "get_host_deps", "host_deps_action", "get_device_screen", "wait_seconds"]
codes: ["devices_unavailable"]
links: ["cases/index", "devices/agent-diagnostics", "devices/agent-update", "devices/automation-bridge", "devices/collect-logs", "devices/connect-a-phone", "devices/control-the-phone", "devices/device-states", "devices/fix-on-the-pc", "devices/host-deps", "devices/installed-apps", "devices/never-do", "devices/offline-or-flapping", "devices/pasted-ai-prompt", "devices/phone-locked", "devices/phone-not-detected", "devices/tunnel-down", "devices/usb-service-windows", "explain/device-and-app-codes", "explain/errors"]
---
# Phone problems — find the right page

You fix connection problems yourself: you read the state, run the typed fix (`host_deps_action`) or a terminal command
on the user's PC, and look again. Read `devices/fix-on-the-pc` first: it says what you do yourself, what you ask the user
for, and which commands you may run. Ask the user only for what only the user can do — a step on the phone, approving
an administrator prompt, a money or irreversible decision, agreeing to interrupt running work. Once a phone is
connected, you can see its screen and do simple things on it (tap, go Home, close an app) — that is for a phone or run
stuck on the wrong screen, not for connection problems (`devices/control-the-phone`).

## First, always
0. `get_phone_verdicts`: one answer per phone, the PC Agent's version first. When it names a cause, follow that
   cause's page (`cases/index`); read further only when it cannot say.
1. `get_device_summary`, then `list_devices` (small pages) and `device_detail` for the phone in question. Device tools
   take the phone's UDID (`deviceId`), not the numeric `rowId`.
2. Check freshness before anything else: an old snapshot is not the phone's current state. A phone whose status says
   `lastKnown` is shown as not ready and its values are the last ones heard (`devices/device-states`). Read the
   phone's `guidance` list too: it can carry both an assignment hint and a freshness or readiness hint, and a healthy
   phone with an assignment can have an empty list.
3. `get_host_deps` — is the PC side healthy?

## If a phone tool refuses
| code | meaning | you can | ask the user | only Titan |
|---|---|---|---|---|
| `devices_unavailable` | Titan could not complete the request because a part of Titan behind the phone tools, or one of its processing steps, failed — it can come back from reading phones (list, one phone, screen or screenshot), from renaming a phone, and from phone actions and commands. It is on Titan's side, not the phone or the PC, and may pass on its own | a READ (phones, screen): wait a little (`wait_seconds`) and read once more. Anything that CHANGES something (rename, phone action, command): never repeat it blindly — read the phone first. Send it again only when that read shows the change clearly did not happen; if you cannot tell, stop and tell the user it is unclear. If the PC also shows a local symptom (the PC Agent not running, a service down), check it locally (`devices/fix-on-the-pc`) | nothing to do on the phone or PC. Reading: "Titan can't show your phones right now — I'll try again shortly." Changing: "Titan couldn't confirm that just now — let me check whether it happened." | still failing after a few minutes: only Titan support can fix it |

## Then pick the page
A state, code or symptom you can read: open `cases/index` first; it names the one page with the fix.

| what you see | page |
|---|---|
| fixing anything on the PC: a terminal command, an administrator prompt, restarting the PC Agent | `devices/fix-on-the-pc` |
| the user pasted a phone or Systems prompt from Titan's **Ask AI** / **Спросить ИИ** or **Copy prompt for AI** / **Скопировать запрос для ИИ** button | `devices/pasted-ai-prompt` |
| no phones at all, or the user wants to add one | `devices/connect-a-phone` |
| the phone is not in the list, or USB shows detached/unknown | `devices/phone-not-detected` |
| the phone is connected but stuck on a popup or the wrong app, or a run is stuck on the phone | `devices/control-the-phone` |
| everything "disconnected"/"stale", or the phone keeps going offline and online | `devices/offline-or-flapping` |
| USB and trust are fine but the tunnel is not ready (iOS 17+) | `devices/tunnel-down` |
| Windows, phone never enumerates, Apple service problems | `devices/usb-service-windows` |
| the automation bridge (WDA) is not ready, failed, wrong version, not signed | `devices/automation-bridge` |
| screen locked or asleep | `devices/phone-locked` |
| the PC Agent is offline or needs an update | `devices/agent-update` |
| the **Systems** tab of **PC Agent** shows something missing | `devices/host-deps` |
| a new phone waits for setup, or its setup was declined or failed | `devices/automation-bridge` step 3 |
| "Phones are locked" / more phones than the plan allows | `explain/errors` (`phone_limit_exceeded`) |
| still broken after the page's steps | `devices/collect-logs` |
| a phone action or run failed and you need the cause | `devices/agent-diagnostics`, `explain/device-and-app-codes` |
| an app is missing, or two versions of an app are installed | `devices/installed-apps` |
| before suggesting anything unusual | `devices/never-do` |

## How to talk about it
Tell the user what you are doing ("I'm restarting the phone connection on your PC.") and ask only for the user steps of
`devices/fix-on-the-pc`, one thing at a time: "Unlock the iPhone and keep it on the desk — tell me when you have."
Never say tunnel, WDA, usbmux, DDI, UDID; say "the phone connection" or "the automation link". After each action, yours
or the user's, read the state again before the next step.
