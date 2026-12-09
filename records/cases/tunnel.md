---
id: cases/tunnel
kind: case
title: "Tunnel cases: the phone connection"
summary: "Read for: tunnel not ready, tunnel failed, phone connection down, tunneld check failed, screenshots hang"
tools: ["device_detail", "get_host_deps", "host_deps_action", "list_agent_diagnostics", "wait_seconds"]
links: ["devices/agent-update", "devices/collect-logs", "devices/fix-on-the-pc", "devices/phone-locked", "devices/phone-not-detected", "devices/tunnel-down"]
outcome: procedure
first_step: "Find the signal you read in the table on this page and follow the card it names; the shared rules F1–F8 are in devices/fix-on-the-pc."
---
# Tunnel cases: the phone connection

Read this when a phone's `tunnel`, the tunneld row, a `tunneld_` check or a tunnel diagnostic is the signal and the agent's own recovery of a stale tunnel did not fix it (procedure and rules F1–F8: `devices/tunnel-down`, `devices/fix-on-the-pc`).

## Signals on this page
| Signal | Meaning | Card |
|---|---|---|
| `tunnel=ready` | tunnel is up — healthy; look at the next field. If the phone still hangs: | TUN01 |
| `tunnel=not_started` | the agent can publish this when prerequisites block a current measurement; it is neither a history of starts nor evidence that the phone never had a tunnel; check USB and trust first (`devices/phone-not-detected`), then wait 2 minutes | `devices/tunnel-down` |
| `tunnel=starting` | being brought up — wait and read again; right after an agent restart on Windows | TUN03 |
| `tunnel=failed` | start or proof failed | `devices/tunnel-down`; repeating after an update: TUN06 |
| `tunnel=paused` | the agent paused it on purpose; right after an agent restart on Windows | TUN03 |
| `tunnel=unknown` | not determined; a missing registry entry gives it while the agent rechecks, and it becomes `starting` or `failed` only when the matching recovery evidence exists; read again fresh; repeating after an update | TUN06 |
| issue `tunnel_failed` | the phone's issue code for a failed tunnel | `devices/tunnel-down` |
| remediation `start_tunneld` | Titan suggests starting tunneld (its row shows it stopped) | `devices/tunnel-down` step 3 |
| remediation `restart_tunneld` | Titan suggests a restart | `devices/tunnel-down` step 3; flipping: TUN02 |
| diagnostic `tunnel_start_failed`, stage "tunnel_start" | one failed start, not proof recovery gave up | `devices/tunnel-down` step 2 |
| diagnostic `tunnel_proof_failed`, stage "tunnel_proof" | the tunnel's proof failed (no listener, a timeout, a permission failure or another cause; the tunnel may never have come up); cause "verification_failed" repeating | TUN06 |
| tunneld row `ok` | healthy | — |
| tunneld row `missing` | tunneld not installed or not registered; right after an update TUN04 | `devices/tunnel-down` step 4 |
| tunneld row `installing` | wait about a minute, read again | — |
| tunneld row "install-failed" | the install did not finish | `devices/tunnel-down` step 4 |
| tunneld row `unknown` | not read yet; with a failed proof after an update | TUN06 |
| tunneld row `checking` is true | being checked now — read again | — |
| tunneld row applicability not "applicable" | not needed on this PC; not a fault | — |
| facet probe `tunnel` blocked by tunneld | fix the tunneld row first | `devices/tunnel-down` |
| observability `unmeasuredReason` `tunnel_not_ready` | the phone is not measured because its tunnel is not ready | `devices/tunnel-down` |
| check `tunneld_registered` `pass`, `tunneld_listening` `pass`, `tunneld_owner_sealed` `pass` | healthy | — |
| check `tunneld_registered` `fail` | the tunnel task or job is not registered: Titan is damaged | TUN04 |
| check `tunneld_registered` `unknown` | not readable without administrator rights; not a verdict | — |
| check `tunneld_listening` `fail` | nothing listens on the tunnel port | TUN04 after an update, else `devices/tunnel-down` |
| check `tunneld_listening` `unknown` | listening ports could not be read; not a verdict | — |
| check `tunneld_owner_sealed` `fail` | something that is not Titan's tunnel holds the port | TUN05 |
| check `tunneld_owner_sealed` `unknown` | owner unreadable or an earlier check did not pass; fix that first | — |

### TUN01 — The tunnel reads ready but every phone action hangs (after an iOS update or reboot)
Signal: `tunnel=ready` while screenshots and phone actions time out; agent log "pmd3-start-failed" with op "mounter_list" and a timeout. The phone is not locked: read `screen` first (`devices/phone-locked`).
Seen on: any
Cause: the tunnel started at boot is stale and hung; the ready flag only proves it is listed, not that it works.
You fix it:
1. `device_detail`: confirm USB attached, `trust` trusted, `screen` not locked.
2. F6 running-work check, then `host_deps_action` with depId tunneld and action restart.
3. `wait_seconds` 30, then `get_host_deps` and `device_detail`; repeat once. Never restart again while it still reads starting.
Ask a person when: the restart is refused, or the phone still hangs after a wait of about two minutes — Linux needs the line in `devices/tunnel-down` step 4 approved (F5); otherwise build the zip (`devices/collect-logs`, preset tunnel) for their manager.

### TUN02 — Every screenshot or chat turn fails and the tunnel keeps flipping
Signal: "observation_failed" on every turn, the phone reconnecting, `tunnel` flipping between ready and failed every few minutes.
Seen on: any
Cause: each tunneld restart drops every tunnel, automation session and screenshot at once, so a restart loop is itself the outage.
You fix it:
1. Do not restart. Read `list_agent_diagnostics` and `device_detail` once.
2. If `tunnel` is not ready, send one `host_deps_action` restart for tunneld (after F6), `wait_seconds` until it reads ready, and then leave it alone for at least five minutes.
Ask a person when: it still flips after that one restart and the five minutes — build the zip (`devices/collect-logs`, preset tunnel) and tell the user to send it to their manager.

### TUN03 — Windows: the tunnel stays down for about 6 minutes after the PC Agent restarts
Signal: `tunnel=paused` or `starting` right after an agent restart; `tunnel_proof_failed` (its uploaded cause has its own mapping and no `reason` field); the local Windows serving-proof log reason "service_process_unavailable"; it comes back alone.
Seen on: Windows, agent below 0.14.9
Cause: the agent did not check a stopped tunnel task at startup.
You fix it:
1. Wait: `wait_seconds` 30 and `device_detail`, up to about 6 minutes in all.
2. Still down after that: the typed restart as in TUN02 step 2, or `devices/tunnel-down`.
3. An agent below 0.14.9: update it (`devices/agent-update`) once the phone works.
Ask a person when: never for the wait; the update needs the user's yes (F6).

### TUN04 — After an update or install the tunnel never starts (task result 96 or 93)
Signal: right after an install or update, port not listening: check `tunneld_listening` `fail`, or `tunneld_registered` `fail`, or tunneld row `missing`; the tunnel task's last result 96 (agent 0.17.1 and newer) or 93 (older); the tunnel logs stay empty.
Seen on: Windows, and macOS when the job is not registered
Cause: the sealed runtime was changed (an update over the old one, antivirus, a hand-run Python) or the task is gone.
You fix it:
1. Read only: the tunnel line of F7, or `STATE.json` from `devices/collect-logs`, to read the last result.
2. Reinstall once with G1 in `devices/agent-update` (keeps the pairing). Never delete files, never run the bundled Python.
3. `get_host_deps` until tunneld is ok and the phone's tunnel is ready.
Ask a person when: the user must approve the administrator prompt; the reinstall is refused or the tunnel is still down afterwards — the zip (preset install) for their manager.

### TUN05 — Another program holds the tunnel port
Signal: check `tunneld_owner_sealed` `fail`, or the tunnel reads ready but belongs to another install, or Titan's tunnel will not start and a macOS install says another program holds port 49151.
Seen on: any
Cause: another program holds port 49151; the installer and the collector can identify a foreign holder, but neither shows how it was started.
You fix it:
1. Read only who owns port 49151: `Get-NetTCPConnection -State Listen -LocalPort 49151` (Windows), `lsof -nP -iTCP:49151 -sTCP:LISTEN` (macOS), `ss -ltnp 'sport = :49151'` (Linux). Titan's own is its sealed Python from the protected runtime folder.
2. Not Titan's: tell the user which program holds it; never start, stop or replace it yourself (F4).
3. Once the port is free: `host_deps_action` with depId tunneld and action start; read again.
Ask a person when: the owner is not Titan's — the user (or their manager) stops that program.

### TUN06 — After an update the tunnel is stale and nothing restarts it
Signal: USB attached, `trust` trusted, tunnel not ready; `tunnel_proof_failed` with cause "verification_failed" and stage "tunnel_proof" repeating; tunneld row `unknown` with no issue; agent log `host-deps.tunneld.mode.unproven` with cause "stale_process" and reason "upgrade_required".
Seen on: Windows, agents that predate the self-heal
Cause: the tunneld left from the old version is judged stale and the agent did not restart it.
You fix it:
1. F6 running-work check, then `host_deps_action` with depId tunneld and action restart.
2. `wait_seconds` 30 twice, then `get_host_deps` and `device_detail`.
3. Read `list_agent_diagnostics`: the proof failure must stop repeating. Never use a raw task or service command (F4).
Ask a person when: the restart is refused or the tunnel is still not ready after about a minute — the zip (`devices/collect-logs`, preset tunnel) for their manager.
