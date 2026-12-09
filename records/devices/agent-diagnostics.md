---
id: devices/agent-diagnostics
kind: reference
title: "Read what the PC Agent itself reported (`list_agent_diagnostics`)"
summary: "Read for: why is the phone not working, agent diagnostics, what did the agent report, phone offline or unverified, developer verification, find the cause, phone problem cause, did the agent update, agent update failed"
tools: ["list_agent_diagnostics", "device_detail", "list_devices", "get_device_screen", "wait_seconds", "get_host_deps", "host_deps_action", "list_device_agent_updates"]
codes: ["agent_not_found", "invalid_page", "invalid_page_size", "agent_diagnostics_unavailable"]
links: ["cases/agent-install-and-update", "devices/agent-update", "devices/automation-bridge", "devices/collect-logs", "devices/fix-on-the-pc", "devices/host-deps", "devices/installed-apps", "devices/offline-or-flapping", "devices/phone-locked", "devices/phone-not-detected", "devices/tunnel-down"]
---
# Read what the PC Agent itself reported (`list_agent_diagnostics`)

Use it when a phone or run problem needs a cause and the phone's own status (`device_detail`) is not enough. It shows
a closed subset of the warnings and errors the Titan PC Agent reported, as short labelled entries; current PC Agent update outcomes stay in the PC's local update log and are not uploaded. It is evidence from the agent, not proof
that a command ran or that a phone is ready. You read it and fix what it points at yourself; the shared rules F1–F8 are
in `devices/fix-on-the-pc`. The user is asked only for a touch on the phone.

## How to call it
1. `device_detail` for the phone: copy `status.agentId`. The tool takes that agent id in the path.
2. `list_agent_diagnostics({path:{agent_id}, query:{deviceId, page, size}})`. `deviceId` (the phone's UDID) is optional and
   narrows the entries to one phone; `page` starts at 1; `size` is 1 to 100 (default 25). Newest first.
   Entries that belong to the PC, not to a phone (such as update outcomes, which current PC Agents do not send), appear only when you leave deviceId out.
3. A missing or someone else's agent id answers `agent_not_found`: re-read the id from `device_detail`.
4. The read can also refuse with HTTP 503 `agent_diagnostics_unavailable` and a one-second `Retry-After`. That is a refusal, not an empty list: wait a second and read again.

## What comes back
- `items`: each has an `entry` with `code`, `level` (warn or error; info only for a successful PC Agent update), `cause`, `stage`, optional `remedy`, optional
  `deviceId`, how many times it repeated (`occurrenceCount`), and when the agent first and last saw it. Around it:
  `firstReceivedAt` and `lastAdvancedAt` are Titan's own clock; the first/last-observed times are the agent's clock. Do not
  compare the two clocks to each other.
- An accepted new or advanced integrity-refusal report (`wda_install_failed`, cause `verification_failed`, stage `wda_install`) can create a Titan administrator alert for the served build; attribution can be deferred or unavailable.
- `drops`: how many entries the agent had to drop (it keeps a bounded queue), per agent start. These counts are for the
  whole agent even when you filter by phone.
- Repeat and drop counts are totals since that agent start or observation window, not lifetime totals. Entries older
  than about a week disappear.

## Reading the entries — what you read and do
After every fix read again. Two failed rounds on the same cause: the Desktop zip (`devices/collect-logs`).
| code | plain meaning | you read, then do |
|---|---|---|
| `wda_assignment_missing` | no automation build assigned to the phone | read the **WDA app** card in `device_detail`. Not requested yet: ask the user to press **Request setup** only after their yes (`devices/automation-bridge` step 3). Already requested: waiting for the manager or Apple is not a fault |
| `wda_assignment_rate_limited` | the agent asked for the assignment too often and is backing off | `wait_seconds` a few minutes, read again; nothing on the PC to fix |
| `wda_install_failed`, `wda_proxy_timeout`, `wda_proxy_rejected` | the automation link on the phone could not be installed or reached | read `device_detail`, fix the prerequisite that is not ready (USB `devices/phone-not-detected`, tunnel `devices/tunnel-down`, screen `devices/phone-locked`; Trust and Developer Mode are the user's touches), then `devices/automation-bridge` |
| `wda_launch_failed`, `developer_service_unavailable`, `agent_internal_failure` | Titan accepts these codes, but current PC Agents do not send them | if one appears, read `device_detail`, then build the Desktop zip (`devices/collect-logs`) |
| `tunnel_start_failed`, `tunnel_proof_failed` | the phone connection (tunnel) did not start or was not proven | `devices/tunnel-down`: you run the typed restart there (`host_deps_action`), then read again |
| `fixed_flow_rejected` | one of Titan's built-in phone routines (network reset, VPN connect, app install, photo share) was refused | read `cause` below; fix what it names; never repeat the routine blindly |
| `app_not_installed` | a required app is not on the phone | `devices/installed-apps`; the user installs the app on the phone, then you read again |
| `phone_offline_or_unverified` | the phone could not be verified, usually no internet on the phone or Developer verification not confirmed | read `get_device_screen` and `device_detail`; check the PC's own network (`devices/offline-or-flapping`); the entry's remedy `phone_internet_and_developer_verification` points the same way: ask the user to check that the iPhone has internet (Wi-Fi or mobile data) and that its developer verification is confirmed, then unlock it and wait |
| `agent_update_installed`, `agent_update_failed` | Titan accepts these codes, but current PC Agents do not send them; update outcomes stay in the PC's local update log | confirm an update by the agent version (`list_devices`, `agentRelease.currentVersion`); `devices/agent-update` has the update steps |

## What `cause` says
They are the agent's own labels: report them in plain words, never as a certain root cause.
| `cause` | plain meaning | you do |
|---|---|---|
| `no_build_assigned` | Titan has not assigned an automation build to this phone | the `wda_assignment_missing` row |
| `rate_limited` | the agent was told to slow down | wait and read again |
| `timeout`, `transport` | no answer in time, or the connection broke | read `device_detail` and the PC's network (`devices/offline-or-flapping`); fix the part that is not ready; read again |
| `verification_failed` | a verification did not pass: at stage `tunnel_proof` the tunnel's proof, at stage `wda_install` the integrity (SHA-256) check of the automation build Titan assigned; the phone's own developer verification arrives as `phone_offline_or_unverified` | stage `tunnel_proof`: `devices/tunnel-down` · stage `wda_install`: use the stage and any `remedy` before sending the user to Developer verification · developer verification: the `phone_offline_or_unverified` row above |
| `invalid_session` | the phone's automation session was no longer valid | it reopens by itself: read again; repeats → `devices/automation-bridge` |
| `invalid_argument` | Titan accepts this value, but the current agent's classifier does not emit it; it maps the relevant fields to `timeout`, `invalid_session`, `permission` or `unknown` | nothing on the PC to fix and nothing to repeat; it repeats → the Desktop zip |
| `unsupported` | Titan accepts this value, but the current agent's diagnostic classifier has no producer for it | if one appears, say so plainly; no fix |
| `app_launch_failed` | an agent label for an app that would not open through the automation link, but the uploaded diagnostic does not keep it as a cause | the user unlocks the phone; read `get_device_screen`; `devices/installed-apps` |
| `configuration` | a setting on the PC or in the agent is wrong | read `get_host_deps` and the agent's status (F7); fix the row it shows (`devices/host-deps`) |
| `permission` | the PC refused the agent access to something | read the local log (F7) for what; fix only what `devices/host-deps` or the row names, through F5; nothing matches → the Desktop zip |
| `io` | a read or write on the PC failed | read the local log (F7) for which; fix only what a guide page names; otherwise the Desktop zip |
| `app_not_installed` | the app is missing from the phone | the `app_not_installed` row |
| `phone_offline_or_unverified` | the phone could not be verified | the `phone_offline_or_unverified` row |
| `unknown` | the agent has no more specific label | read `device_detail` and the local log (F7); fix what they show; two failed rounds → the Desktop zip |
| `installed` | the update succeeded (a meaning from the PC's local update log) | — |
| `download_failed`, `download_mismatch`, `updater_unavailable`, `updater_not_started`, `updater_refused`, `update_busy`, `install_failed`, `install_incomplete`, `install_interrupted`, `relaunch_failed` | meanings from the PC's local update log: the ways a PC Agent update fails | `devices/agent-update` G1; `update_busy`: wait about five minutes, then read the local update log (F7); `relaunch_failed`: start the agent (`devices/offline-or-flapping`); `install_failed`, `install_incomplete`, `install_interrupted` on a Mac: UPD03 in `cases/agent-install-and-update`. `download_mismatch` never means accept the file |

## What `stage` says
Where in the chain the agent stopped. Fix the stage's own page, then read again.
- `assignment` — the build assignment: `devices/automation-bridge` step 3.
- `inventory` — reading the phone's app list: the phone connection (`device_detail`; `devices/phone-not-detected`).
- `required_app` — a required app is missing: `devices/installed-apps`.
- `developer_verification` — the phone's developer verification: the remedy `phone_internet_and_developer_verification`.
- `wda_install`, `wda_launch`, `wda_proxy` — the automation link: `devices/automation-bridge`.
- `tunnel_start`, `tunnel_proof` — the phone connection: `devices/tunnel-down`.
- `fixed_flow` — one of Titan's built-in routines: read its `cause`.
- `snapshot_settings` — Titan accepts this stage, but the current agent's classifier does not produce it; if one appears, read `device_detail`, then its `cause`.
- `agent_runtime` — the agent itself (current agents report no code at this stage).
- `agent_update` — a PC Agent update: `devices/agent-update`.

## When it does not help
Empty list, an old one, or only entries that do not match the symptom: read the PC locally yourself (F7: the agent's
status, its live log, the process and the tunnel) and fix what shows. If that finds nothing either, say plainly that Titan
has no recorded cause, build the Desktop zip (`devices/collect-logs`) and tell the user to send it to their manager. Do not guess a cause and do not repeat
actions to provoke one.
