---
id: explain/device-and-app-codes
kind: reference
title: "Phone and app codes — what each means and who can fix it"
summary: "Read for: phone not ready, app not installed, app launch failed, device command failed, not confirmed, may have executed, wda assignment, trust required, vision unavailable, snapshot missing, catalog unavailable, why did the phone action fail"
tools: ["list_devices", "device_detail", "get_device_screen", "device_action", "list_device_apps", "set_device_app_choice", "list_agent_diagnostics", "read_run_transcript", "wait_seconds"]
codes: ["device_ios_update_required", "device_trust_required", "device_command_timeout", "device_command_uncertain", "device_session_unavailable", "device_wrong_state", "device_command_rejected", "device_busy", "device_result_too_large", "device_vision_unavailable", "device_vision_unmeasured", "device_screen_unavailable", "device_invalid_result"]
links: ["build/7-improve-it", "devices/agent-diagnostics", "devices/agent-update", "devices/automation-bridge", "devices/collect-logs", "devices/device-states", "devices/fix-on-the-pc", "devices/index", "devices/installed-apps", "devices/offline-or-flapping", "devices/phone-not-detected"]
---
# Phone and app codes — what each means and who can fix it

Where you see them: the `guidance` list on a phone (`device_detail`), a refusal from a phone tool, and the replies
inside a run's steps (`read_run_transcript`). Never show a code to the user: say the plain meaning. Rule for every row
marked "may have happened": look at `get_device_screen` before doing anything else, and never repeat the action blind.

## On a phone's `guidance` list (what to tell the user about a phone that is not ready)
| code | meaning | you can | ask the user | only Titan |
|---|---|---|---|---|
| `snapshot_missing` | Titan has not received any status for this phone yet | `wait_seconds`, then `device_detail` again; if it stays missing for minutes, check yourself whether the PC Agent runs and start it (`devices/offline-or-flapping`) | nothing | — |
| `automatic_recovery` | the PC Agent is measuring or retrying a check by itself | wait and look again; never act on the phone meanwhile; if it never ends, read the PC (`devices/fix-on-the-pc`) | nothing | the PC shows no cause: the Desktop zip (`devices/collect-logs`) |
| `trust_required` | the phone has not trusted this computer | nothing | "Unlock the iPhone and tap Trust, then enter the passcode." | — |
| `wda_assignment_missing` | no automation build is assigned to this phone | nothing | "Open the phone in **Devices**, tab **Phone status**, card **WDA app**. If it shows **Request setup**, press it; otherwise it shows how far the setup is." The request cannot be taken back in the app, so get a yes first (`devices/automation-bridge` step 3) | a Titan manager approves the request, then Titan prepares the phone |
| `reason_unknown` | the phone is not ready and its report names no known cause | read every part in `device_detail` (`devices/device-states`), then `list_agent_diagnostics` (`devices/agent-diagnostics`), then read the PC (`devices/fix-on-the-pc`) | one small hands-on check if a part points to one | still unknown after two failed rounds: the Desktop zip (`devices/collect-logs`) |
The other guidance codes (`snapshot_stale`, `agent_disconnected`, `usb_detached`, `screen_asleep`) are in
`devices/device-states`.

`device_trust_required` is the same problem refused while connecting a phone: Titan has sent a pairing handshake and still has no
trusted observation; it has no evidence that the Trust question appeared on the phone. After the user taps Trust, connect again once.

`device_busy` is a capacity refusal before dispatch: nothing was sent. `device_result_too_large` can leave an action's effect unknown: read fresh evidence (`get_device_screen`) before any other action.

## In a run's step replies
| code | meaning | you can | ask the user | only Titan |
|---|---|---|---|---|
| `device_not_found` | no phone with that identifier on this account (removed, never added, or the numeric row id was used instead of the UDID) | `list_devices` and copy the UDID (`deviceId`) | if the phone is missing from the list: "Is it plugged in and added in Titan?" (`devices/phone-not-detected`) | — |
| `device_not_ready` | the phone could not take the action now. Read the reply's `delivery`: `not_sent` means nothing happened; anything else means it may have happened, so `get_device_screen` first | `device_detail`; follow `devices/index` | the one hands-on step that page names | — |
| `device_timeout` | no confirmation arrived in time; the action may have happened | `get_device_screen` to see the real state | nothing yet | repeated timeouts on a ready phone: read the PC (`devices/fix-on-the-pc`) before the Desktop zip (`devices/collect-logs`) |
| `device_ios_update_required` | a NEW strategy runs only on iOS 18 or later and this phone is older | — | "Update the iPhone to iOS 18 or later (Settings → General → Software Update), then I'll run it." | — |
| `device_rejected` | the phone side did not confirm the action; it may have happened | `get_device_screen`, then `list_agent_diagnostics` | nothing yet | the cause is not in the code; read the failure cause below |
| `device_unavailable` | the step failed or its outcome is unresolved: the link may have dropped mid-action (it may have happened), but the same code also covers failures before anything was sent, such as an unavailable app catalog or a missing device | `device_detail`, then `get_device_screen` | "Keep the phone plugged in and unlocked." | — |
| `vision_unavailable` | Titan could not read the screen for this step; the action's effect is unknown | `get_device_screen` once; if it also refuses, treat the phone as not ready | "Wake and unlock the phone." | repeated on a ready phone: collect logs |
| `vision_unmeasured` | Titan has no usable screen reading yet; effect unknown | wait a few seconds, `get_device_screen` | nothing | same as above |
| `app_catalog_unavailable` | Titan's list of known apps could not be read right now | wait, retry the same read once; still failing a few minutes later: read the PC (`devices/fix-on-the-pc`) | nothing | still failing after that: the Desktop zip (`devices/collect-logs`) |
| `install_app_store_id_missing` | the app the step wanted to install has no App Store entry on file at Titan | nothing: you cannot add it | ask the user to install the app on the phone by hand, then `list_device_apps` | Titan must add the entry |
| `tool_contract_unavailable` | one phone action of the strategy could not be prepared; it also happens when the strategy's saved tool contract or release lacks a tool the step uses | retry the run once; if the strategy is the user's own, re-save and re-release it with the tool included (`build/7-improve-it`) | if it is a shared strategy: fix your copy of its release (`goals/fix-a-failed-run` step 3) | still failing after that: Titan support |

## In REST/MCP phone-tool refusals (`device_action`, `get_device_screen`, `list_device_apps`)
| code | meaning | you can | only Titan |
|---|---|---|---|
| `device_command_timeout` | no confirmation arrived in time; the action may have happened | `get_device_screen` first, never resend blind | repeated on a ready phone: read the PC (`devices/fix-on-the-pc`) before the Desktop zip (`devices/collect-logs`) |
| `device_command_uncertain` | the result is unknown; the action may have happened | `get_device_screen` first | same |
| `device_session_unavailable` | the phone's bound session changed or is unavailable, before or during the action; an action that was in flight can have an unknown effect | `device_detail`, then `get_device_screen`; "Keep the phone plugged in and unlocked." | — |
| `device_invalid_result` | the command receipt was invalid, or the device geometry was rejected before anything was done; the code alone does not show that an action ran | `get_device_screen` first, never resend blind | repeated on a ready phone: collect logs |
| `device_wrong_state` | the phone is not ready for this; nothing was sent | `device_detail`, `devices/index` | — |
| `device_command_rejected` | the action was refused, usually by the PC Agent; the backend can also produce it itself after a complete app list proves the requested app is absent | read `diagnostic.cause` and `stage` (below); `get_device_screen` | cause not listed: `list_agent_diagnostics` |
| `device_vision_unavailable`, `device_vision_unmeasured`, `device_screen_unavailable` | no usable screen reading; read-only refusals, nothing was changed | look at the screen state first (`devices/phone-locked`): ask to unlock only when it is confirmed locked; retry only the read later | repeated on a ready phone: collect logs |

## Failure cause on a failed phone action (when a refusal or a run carries it)
A refused phone action, and a failed run (`lastCommandFailure`), can carry a closed diagnosis: a **cause** and a
**stage**. It is evidence about the most recent failed command, not proof that it ended the run.
| cause | meaning | do |
|---|---|---|
| `app_not_installed` | a fresh app list proves the app is not on the phone, or (list unreadable, strategy steps) every approved version was tried and refused as not installed | `devices/installed-apps` |
| `app_choice_required` | several approved versions of the app are installed and none is chosen | `devices/installed-apps` |
| `wda_rejected` / `wda_unreachable` | the phone's automation link refused / did not answer | `devices/automation-bridge` |
| `unknown_operation` | read it with its `stage`. At stage `admission`: the connected PC Agent lacks the capability this action needs, so update it. At any other stage: the PC Agent did not recognize the operation (for example its automation link was not ready yet, or the operation is not allowed), which does not by itself prove the PC Agent is old, so read fresh evidence (`device_detail`, `list_agent_diagnostics`) before updating | `devices/agent-update` |
| `device_not_ready` | the phone was not ready | `devices/index` |
| `inventory_unavailable` | the app list could not be read (this is NOT proof the app is missing) | wait, `device_detail`, try once more |

Stage says how far it got: `admission` = refused before the phone was asked to do anything; `inventory` = a read-only
app-list command may have gone to the phone, but the requested launch was not sent (safe to fix and try again either way); `execution` and `verification` = the phone may have done it, so look at the screen first.
Only the agent-reported diagnostics (`devices/agent-diagnostics`) also carry a **remedy** hint.
