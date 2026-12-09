---
id: cases/phone-readiness
kind: case
title: "Phone readiness cases: a phone's own status"
summary: "Read for: phone not ready, quarantined, screen asleep, supervision, issue code, app not installed"
tools: ["device_detail", "list_agent_diagnostics", "get_device_screen", "list_device_apps", "set_device_app_choice", "list_device_agent_updates"]
links: ["cases/agent-connection", "cases/phone-readiness-more", "cases/tunnel", "cases/usb-and-trust", "cases/wda", "devices/agent-diagnostics", "devices/agent-update", "devices/automation-bridge", "devices/collect-logs", "devices/control-the-phone", "devices/device-states", "devices/fix-on-the-pc", "devices/host-deps", "devices/installed-apps", "devices/never-do", "devices/phone-locked", "explain/device-and-app-codes", "recipes/vpn-connect"]
outcome: procedure
first_step: "Find the signal you read in the table on this page and follow the card it names; the shared rules F1–F8 are in devices/fix-on-the-pc."
---
# Phone readiness cases: a phone's own status

Read this when a phone's `readiness`, `lifecycle`, `ddi`, `screen`, supervision, issue code, guidance or provisioning check is the signal, or an app on the phone is (rules F1–F8: `devices/fix-on-the-pc`; the meanings: `devices/device-states`). The probe-level facets, readiness profiles and phone-action refusals are on `cases/phone-readiness-more`.

## Signals on this page
| Signal | Meaning | Card |
|---|---|---|
| `readiness=ready` | ready for automation — healthy | — |
| `readiness=not_ready` | not ready; read the issue code, guidance and the rows below | `devices/device-states` |
| `readiness=recovering` | Titan is fixing it; wait and read again | — |
| `readiness=quarantined` | recovery gave up | `devices/device-states` |
| `readiness=unknown` | no evidence yet; check the report is fresh | `cases/agent-connection` CON04 |
| `lifecycle=tunnel_starting` | internal to the device actor; the attached-phone snapshot derives its lifecycle from trust and publishes `attached` or `trust_pending`; read the `tunnel` field for tunnel progress | `cases/tunnel` |
| `lifecycle=wda_starting` | internal to the device actor; read the `wda` field for WDA progress | `cases/wda` |
| `lifecycle=ready` | healthy | — |
| `lifecycle=busy` | the device actor is doing an action (do not interfere unless a run is stuck); the attached-device snapshot derives its lifecycle from trust, so current agents do not show this value there | `devices/control-the-phone` |
| `lifecycle=recovering` | the agent is recovering the phone; wait; current agents report readiness `recovering` with it, and readiness `ready` beside it is an older agent: PHN06 | PHN06 |
| `lifecycle=quarantined` | the agent gave up after repeated failures | `devices/device-states` |
| `lifecycle=unknown` | no evidence yet | `cases/agent-connection` CON04 |
| `ddi=mounted` | developer disk image mounted — healthy | — |
| `ddi=mounting` | mounting; wait a minute | — |
| `ddi=not_mounted` | not mounted; Developer Mode must be on; usually resolves itself | WDA13 in `cases/wda` |
| `ddi=unknown` | not determined; read again | — |
| `screen=awake` | healthy | — |
| `screen=asleep` | the screen is asleep; confirm with `get_device_screen` | `devices/phone-locked` |
| `screen=unknown` | not proof it is locked; do not ask the user to unlock | `devices/phone-locked` |
| `supervised=supervised` | the phone is supervised — healthy | — |
| `supervised=unsupervised` | not supervised; needed only for some tools | PHN01 |
| `supervised=unknown` | not determined; read again | — |
| `supervisionStage=ready` | supervision complete — healthy | — |
| `supervisionStage=needs_erase` | the current agent does not emit this stage; it emits `awaiting_supervise` and `needs_supervise` from intake markers | PHN01 |
| `supervisionStage=awaiting_supervise` | waiting to be supervised | PHN01 |
| `supervisionStage=needs_supervise` | the phone must be supervised | PHN01 |
| `supervisionStage=needs_configure` | the phone must be configured | PHN01 |
| `supervisionStage=unknown` | not determined; read again | — |
| issue `presence_uncertain` | the agent cannot confirm the phone is plugged in | `devices/device-states` |
| issue `observability_lost` | the agent lost sight of the phone; it is not gone | `devices/device-states` |
| issue `presence_source_down` | the PC's phone-presence source is down | `cases/agent-connection` |
| issue `recovery_in_progress` | Titan is fixing it; wait | — |
| issue `quarantined` | recovery gave up | `devices/device-states` |
| issue `unknown` | cause unknown; read the phone, diagnostics and the PC | `devices/device-states` |
| guidance `screen_asleep` | the screen is asleep (action `check_phone_usb`) | `devices/phone-locked` |
| guidance `automatic_recovery` | the agent measures or retries by itself (action `wait`) | `explain/device-and-app-codes` |
| guidance `reason_unknown` | not ready, no known cause | `explain/device-and-app-codes` |
| guidance `snapshot_missing` | Titan has received no status from the PC Agent for this phone yet (action `wait`) | `explain/device-and-app-codes` |
| guidance action `ask_administrator` | the WDA setup request; it also accompanies `reason_unknown` when no specific blocker or automatic recovery is known | `devices/automation-bridge` step 3 |
| guidance action `wait` | wait and read again | — |
| guidance action `check_phone_usb` | check the cable | `cases/usb-and-trust` |
| guidance action `reconnect_agent` | bring the PC Agent back | `cases/agent-connection` CON04 |
| provisioning check `supervised`, `trusted`, `wifiProfile`, `trustPopupBlocked`, `developerMode`, `passcodeOff` | one setup check each; status `ok` is healthy | PHN02 |
| provisioning check status `warn` | a check warns | PHN02 |
| provisioning check status `fail` | a check failed | PHN02 |
| provisioning check key `unknown` | an unnamed check; read the whole phone | `devices/device-states` |
| diagnostic `fixed_flow_rejected` | one built-in routine was refused | PHN03 |
| diagnostic `app_not_installed` | a required app is not on the phone | PHN04 |
| diagnostic `phone_offline_or_unverified` | the phone could not be verified | WDA06 in `cases/wda` |
| remedy `phone_internet_and_developer_verification` | the phone needs internet and the developer app verified | WDA06 in `cases/wda` |
| diagnostic `agent_internal_failure` | Titan accepts it; current agents do not send it | `devices/agent-diagnostics` |
| error cause `app_not_installed` | a fresh app list proves the app is absent | PHN04 |
| error cause `app_choice_required` | several approved versions installed, none chosen | PHN05 |
| error cause `wda_rejected` | the phone's automation link refused the command | WDA14 in `cases/wda` |
| error `app_choice_invalid` | the chosen identifier is not an approved version of the app, or the approved catalog, version set or membership changed since the choice; an uninstalled chosen app gives `app_not_installed` instead | PHN05 |
| error cause `inventory_unavailable` | the app list could not be read; not proof it is absent | `explain/device-and-app-codes` |
| error `app_catalog_unavailable` | Titan's app list is unavailable now | `explain/device-and-app-codes` |
| offered action `install`, `start`, `restart` | a fix kind Titan lists for a row | `host_deps_action` pairs in `devices/fix-on-the-pc` F2 |
| offered action `setup`, `Unknown` | a fix kind with no typed tool | `devices/host-deps` |

### PHN01 — The phone must be erased or supervised
Signal: `supervisionStage` `needs_erase`, `awaiting_supervise`, `needs_supervise` or `needs_configure`; `supervised` `unsupervised`.
Seen on: any
Cause: the phone has not gone through Titan's supervised setup. It matters only for tools that need it (network reset), never for a connection fix.
You fix it:
1. `device_detail`: read the stage and the provisioning checks; tell the user in plain words what is missing.
2. No tool erases or supervises a phone, and you never start it or call it a fix (`devices/never-do`).
Ask a person when: always — the user decides in the Titan app, which asks them to confirm before anything is erased; their manager for any other case.

### PHN02 — A provisioning check warns or fails
Signal: a check key with status `warn` or `fail` in `device_detail`.
Seen on: any
Cause: setup is incomplete: `trusted` — no Trust yet, or a warning because the phone or USB service did not answer and trust is inconclusive; `developerMode` — off; `passcodeOff` — a passcode is set; `trustPopupBlocked` — the Trust popup is blocked; `wifiProfile` — the Wi-Fi profile is not installed, or a warning because the probe failed or timed out; `supervised` — see PHN01.
You fix it:
1. `device_detail`: name the failing check in plain words.
2. `trusted`: `cases/agent-connection` CON06. `developerMode`: WDA13 in `cases/wda`.
3. Read again after each step the user takes.
Ask a person when: always, the user on the phone; never turn the passcode off as a fix (`devices/never-do`); a Wi-Fi profile or supervision problem — their manager.

### PHN03 — A built-in routine was refused (`fixed_flow_rejected`)
Signal: diagnostic `fixed_flow_rejected` with cause "timeout", "invalid_session", "permission" or "unknown", stage "required_app", "inventory" or "fixed_flow".
Seen on: any
Cause: one of Titan's routines (network reset, VPN connect, app install, photo share) stopped; the cause says how, not why.
You fix it:
1. `list_agent_diagnostics` for the phone, `get_device_screen`: look at what the phone shows.
2. "timeout": check the PC's network and the phone; "invalid_session": it reopens by itself, read again; "permission" or "unknown": the cause table in `devices/agent-diagnostics`.
3. Never repeat the routine blindly.
Ask a person when: the screen shows a prompt only the phone can answer, the user taps it; two failed rounds — the Desktop zip (`devices/collect-logs`).

### PHN04 — A required app is not on the phone (the VPN step fails because ExpressVPN is missing)
Signal: diagnostic `app_not_installed` (cause "app_not_installed", stage "required_app" or "inventory"); a VPN run step "vpn_effect_unconfirmed" or log `fixed.io.rejected`.
Seen on: any
Cause: the app the step opens is not installed; the VPN input name is trimmed and matched without regard to case to ExpressVPN, but a spaced "Express VPN" is still refused.
You fix it:
1. `list_device_apps`: confirm the app is absent (an unreadable list is not proof).
2. `recipes/vpn-connect` for the VPN needs; you cannot install apps (`devices/control-the-phone`).
3. After the user's step, `list_device_apps` again.
Ask a person when: always, the user on the phone: install the app from the App Store and sign in.

### PHN05 — An app will not open: the phone has another version of it
Signal: run step `device_rejected` with no reason, or a refusal with cause `app_choice_required` or error `app_choice_invalid`; screenshots work while every launch fails.
Seen on: any
Cause: the phone's TikTok is a regional or re-signed build with another identifier than the standard one.
You fix it:
1. `list_device_apps`: find the installed identifiers; ask the user in plain words which copy to use.
2. `set_device_app_choice` with a listed identifier (`devices/installed-apps`), then start the action again.
Ask a person when: the user cannot tell which copy to use — ask them to open each and say which one they use.

### PHN06 — Erase or supervise is refused as busy forever on a phone that shows Ready
Signal: erase or supervise refused as busy; `readiness=ready` while `lifecycle` stays `recovering` or `quarantined` (older agents only: current agents report readiness `recovering` or `quarantined` for those lifecycle values).
Seen on: any, older agents
Cause: after a tunnel flap the agent's own phone state stayed stuck; newer agents reset it from a fresh Ready check.
You fix it:
1. `device_detail`: confirm the mismatch; `list_device_agent_updates`, update an older agent (`devices/agent-update`).
2. Do not start the erase or supervise yourself.
Ask a person when: always — their manager, with the phone replugged by the user if it persists on the newest agent.
