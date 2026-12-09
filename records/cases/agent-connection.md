---
id: cases/agent-connection
kind: case
title: "Pairing, phone trust and the agent's connection"
summary: "Read for: agent offline, not paired, phone trust, trust prompt, status stale"
tools: ["get_host_deps", "device_detail", "list_device_agent_updates", "wait_seconds"]
links: ["devices/agent-update", "devices/connect-a-phone", "devices/device-states", "devices/fix-on-the-pc", "devices/index", "devices/never-do", "devices/offline-or-flapping", "devices/phone-not-detected", "explain/errors"]
outcome: procedure
first_step: "Find the signal you read in the table on this page and follow the card it names; the shared rules F1–F8 are in devices/fix-on-the-pc."
---
# Pairing, phone trust and the agent's connection

Read this when the PC Agent's link to Titan, the pairing, a phone's `trust` or the freshness of a phone's status is the signal and the agent's own reconnecting did not fix it (rules F1–F8: `devices/fix-on-the-pc`).

## Signals on this page
| Signal | Meaning | Card |
|---|---|---|
| `agent.connectivity` "connected" | agent is connected — healthy | — |
| `agent.connectivity` "connecting" | pairing in progress, paired and reaching Titan, or Titan unreachable since this agent process started; wait a minute, then read again | CON02 right after pairing, else CON04 |
| `agent.connectivity` "not_paired" | never paired, or the pairing was revoked | CON01 |
| `agent.connectivity` "offline_retrying" | was connected, Titan unreachable now; check the network (`devices/offline-or-flapping` step 2) and wait | CON04 |
| `agent.connectivity` "repair_needed" | the sign-in expired or was refused | CON03 |
| `agent.paired` true | healthy | — |
| `agent.paired` false | not paired | CON01 |
| `agent.paired` null | the agent did not answer | CON04 |
| `agent.installed` false | no installed-package record; if `agent.responding` is true read it as unknown | `devices/connect-a-phone` part 1 |
| `agent.responding` false | the agent's local page did not answer | CON04 |
| `connection.state` `connected` | healthy | — |
| `connection.state` `disconnected` | Titan sees the agent down | CON04, flipping CON05 |
| `connection.state` `revoked` | the pairing was revoked | CON01 |
| reason `awaiting_first_report` | paired, no host report yet; wait a minute | CON04 if it stays |
| reason `agent_disconnected` | fallback rows: the agent is disconnected | CON04 |
| reason `agent_revoked` | fallback rows: the agent is revoked | CON01 |
| reason `snapshot_stale` | fallback rows are old | CON04 |
| `authPosture` `configured` | healthy | — |
| `authPosture` `missing` | the current agent publishes `configured`, so this is not sent; an absent host snapshot gives a null posture; diagnose a missing credential with local `agent.connectivity` or the cloud pairing state | CON01 |
| `authPosture` `invalid` | not sent by the current agent; an explicit credential refusal stops its publisher and retires the credential | CON03 |
| `authPosture` `unknown` | read again | — |
| `transportPosture` `connected` | healthy | — |
| `transportPosture` `connecting` | emitted by the local connectivity projection; the current cloud publisher reports `connected`; wait and read again | CON02 |
| `transportPosture` `disconnected` | the backend derives a disconnection as `connection.state` `disconnected`; the current agent's published transport posture is `connected` | CON04 |
| `transportPosture` `degraded` | the current cloud publisher emits `connected`; detect dropped connections from `connection.state` and its timestamp across reads | CON05 |
| `transportPosture` `unknown` | read again | — |
| issues `auth_missing`, `auth_invalid` | the agent's sign-in; update check before any re-pair | `devices/device-states` |
| `trust` `trusted` | healthy | — |
| `trust` `pending` | the Trust prompt is shown and not accepted; ask the user to unlock and tap Trust; never shown: CON06 | CON06, CON08 |
| `trust` `untrusted` | the phone refused trust; on a supervised phone a pending trust probe after a repair attempt can also show as `untrusted` | CON06 |
| `trust` `unknown` | not determined; read again; stuck on Windows | CON07 |
| guidance `trust_required` | the phone has not trusted this PC | CON06 |
| issue `device_trust_pending` | ask the user to unlock and tap Trust, then read again | CON06, CON08 |
| phone-add candidate `trustState` `needs_trust` | a phone offered for adding whose trust is pending or untrusted; ask the user to unlock and tap Trust | CON06 |
| `snapshotState` `fresh` | current report — healthy; fresh is not ready | — |
| `snapshotState` `stale` | old report (guidance `snapshot_stale`); the phone may be fine | CON04 |
| `snapshotState` `disconnected` | agent down (guidance `agent_disconnected`); not an unplugged phone | CON04 |
| `snapshotState` `missing` | never reported (guidance `snapshot_missing`) | CON01, CON04 |
| `source` `agent_snapshot` | built from an agent report — healthy | — |
| `source` `device_row_only` | only the stored phone row, no report | CON04 |
| `sourceHealth` `source_unavailable` | the PC's phone-presence source is down | read the hints below |
| `sourceHealth` `unknown` | read again | — |
| recovery hint `await_inventory_recovery` | wait for the PC's phone list to recover: `wait_seconds` 30 twice; persists: `devices/phone-not-detected` | — |
| recovery hint `await_agent_reconnect` | wait for the agent to reconnect | CON04 |
| summary `fresh`, `ready` | counts: current reports; fresh and ready | — |
| summary `blocked` | fresh phones that are not ready | `devices/index` |
| summary `stale`, `disconnected`, `unknown` | counts without a fresh report | CON04 |
| `overPhoneLimit` true | the account is over its phone limit; all phones are locked | `explain/errors` |
| local status "rate_limited" | Titan asked the agent to slow down; wait, nothing to fix | — |

### CON01 — The PC Agent is not paired or its pairing was revoked
Signal: `agent.connectivity` "not_paired" or `agent.paired` false; `connection.state` `revoked` or reason `agent_revoked`; `authPosture` `missing`.
Seen on: any
Cause: never paired, or a new pairing code or a computer change ended it (one computer per account).
You fix it:
1. `get_host_deps`: confirm the state and ask when the user last paired or changed computer.
2. Never make a code yourself or "to refresh" (`devices/never-do`).
3. Guide the pairing, one click at a time: `devices/connect-a-phone` part 2.
Ask a person when: always, the user clicks in the web app and in the agent's window.

### CON02 — Paired, but the agent never connects ("Paired — relaunch to finish")
Signal: right after pairing `agent.connectivity` "not_paired" or "connecting"; agent log `ui.pair.restart_failed`.
Seen on: Windows
Cause: the restart after pairing failed; the pairing itself is fine.
You fix it:
1. Do not make a new code.
2. Have the user quit the agent from its window or tray icon; then start it once (`devices/offline-or-flapping` step 2, one copy).
3. `get_host_deps` until `connection.state` is `connected`.
Ask a person when: the user must click Quit agent (F1).

### CON03 — Shows offline after pairing, or "repair_needed"
Signal: `agent.connectivity` "repair_needed" or `authPosture` `invalid`; agent log `cloud.ws.connect.auth-rejected` or `pairing.credential_rejected`; often after a new code was made.
Seen on: any
Cause: a new code revokes the credential the agent holds, or the sign-in expired.
You fix it:
1. `list_device_agent_updates`: an agent below the minimum is updated first (`devices/agent-update`).
2. Make no code. One clean restart of the agent (F6, F8, then its start line).
3. `get_host_deps` again.
Ask a person when: it is still "repair_needed" after step 2 — the user pairs again (`devices/connect-a-phone` part 2).

### CON04 — All phones offline and "PC Agent is not responding"
Signal: `agent.responding` false, `connection.state` `disconnected`, `snapshotState` `disconnected` for every phone; agent log `agent.shutdown.requester` when it was quit from the tray.
Seen on: any
Cause: the agent was quit, never started, or crashed.
You fix it:
1. Read the process (F7) and the status line; on Windows ignore the `--internal-tunneld-runner` line.
2. Not running: F6, then start it, one copy (`devices/offline-or-flapping` step 2). Running but offline: check the network there.
3. Read `get_host_deps`: ready again about a minute later.
Ask a person when: no terminal on that PC — the user starts it from the Start menu or Applications.

### CON05 — The phone flaps between connected and offline
Signal: `connection.state` or `transportPosture` flipping; a run log of about 100 bytes holding only the preflight line (a second launch that exited at the lock).
Seen on: any
Cause: two agents on one pairing, or rapid kill and relaunch.
You fix it:
1. Read the processes (F7): two agent lines that are not `--internal-tunneld-runner` mean two copies.
2. One clean stop (F6, F8), one start. Never kill by name.
3. Read again for a few minutes.
Ask a person when: F8 is refused — the user quits it from the tray.

### CON06 — A phone that trusted this PC before never shows the Trust prompt
Signal: `trust` `pending`, `untrusted` or `unknown`, guidance `trust_required`; USB attached; the user sees no prompt.
Seen on: any, often a new computer
Cause: iOS kept an old trust state.
You fix it:
1. `device_detail`: confirm USB is attached and read `trust`.
2. Read again after each step the user takes.
Ask a person when: always, the user on the phone. First ask: unlock the phone, unplug it, plug it back in and tap Trust when the prompt appears. Second ask, non-routine and only after that one replug brought no prompt: Settings, General, Transfer or Reset iPhone, Reset, Reset Location & Privacy (say what it resets, get a yes), replug, tap Trust.

### CON07 — Windows: a trusted phone is stuck on "Unlock the phone and tap Trust"
Signal: `trust` `unknown` with `trust_required`, every retry refused, the phone already trusted.
Seen on: Windows, agent below 0.13.7
Cause: the agent's trust check always exited.
You fix it:
1. `list_device_agent_updates`; update the agent (`devices/agent-update`, F6 first).
2. The user removes and adds the phone again (`devices/connect-a-phone` part 3).
Ask a person when: the user agrees to interrupt work and approves the installer prompt.

### CON08 — A supervised phone stays at Trust pending with no popup
Signal: `trust` `pending` for the whole session on a phone `device_detail` shows supervised; log `device.supervision.probe-failed` repeating.
Seen on: any, supervised phones only
Cause: supervised phones show no Trust popup and the automatic repair needs a supervision key.
You fix it:
1. Confirm in `device_detail` that the phone is supervised and `trust` has not changed.
2. Nothing on this PC fixes it; do not erase, reset or re-supervise it (`devices/never-do`).
Ask a person when: always — their manager repairs it with the supervision key.

### CON09 — The agent is healthy but connects and drops in a loop after an update
Signal: `agent.connectivity` alternating "connecting" and "connected" while the agent runs; phones appear and vanish.
Seen on: any
Cause: not established. The publisher reconnects after any failed status send, so flapping alone does not show that Titan rejected a status value.
You fix it:
1. `list_device_agent_updates` and the process (F7): confirm one healthy agent.
2. Do not re-pair or reinstall.
Ask a person when: always — tell the user to report it to their manager.
