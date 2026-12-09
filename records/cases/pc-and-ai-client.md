---
id: cases/pc-and-ai-client
kind: case
title: "The PC itself and your own AI client"
summary: "Read for: pc check failed, two agents running, screenshots unavailable, command refused, ai client sandbox"
tools: ["get_host_deps"]
links: ["cases/agent-connection", "devices/collect-logs", "devices/fix-on-the-pc", "devices/offline-or-flapping"]
outcome: procedure
first_step: "Find the signal you read in the table on this page and follow the card it names; the shared rules F1–F8 are in devices/fix-on-the-pc."
---
# The PC itself and your own AI client

Read this when a PC check of the log collector, the agent's state file, a stray PC process or a refusal of your own AI client is the signal (rules F1–F8: `devices/fix-on-the-pc`; the collector: `devices/collect-logs`).

## Signals on this page
| Signal | Meaning | Card |
|---|---|---|
| check `agent_single_instance` `pass` | one agent runs — healthy | — |
| check `agent_single_instance` `fail` | two or more agent processes run | PC01 |
| check `agent_single_instance` `warn` | the agent process is not running | CON04 in `cases/agent-connection` |
| check `agent_single_instance` `unknown` | the process list was unreadable, or only an elevated process was seen; not a verdict | read the agent status (F7) |
| check `agent_state_fresh` `pass` | the state file is current — healthy | — |
| check `agent_state_fresh` `warn` | no state file, the agent does not answer, or the file is older than 90 seconds | CON04 in `cases/agent-connection` |
| check `agent_state_fresh` `unknown` | the state file exists but could not be read; run the collector once more | — |
| `agent_state_file.present` false | no state file on disk: never written, or not installed | CON04 in `cases/agent-connection` |
| `agent_state_file.fresh` false | the file is stale, the agent does not answer, or the file is absent or unparseable; check `present` and the collector's freshness verdict before diagnosing a stale file | CON04 in `cases/agent-connection` |
| `platform.os` windows, macos, linux | not a fault: it picks the command form; the collector is served for Windows and macOS, and its output records `collector.os` | — |
| `vision_unavailable` on the first step of every run with the screenshot service blocked | `vision_unavailable` also covers capture and vision-processing failures, and even `port_occupied_unhealthy` has several causes; only the agent log "screenshot-sidecar.reclaim-foreign-holder" shows it judged the holder of port 9001 not its own | PC02 |
| a refusal from your own command or tool: "The network address is invalid.", "Access to a CIM resource was not available to the client", "Access is denied. (os error 5)" on the client's temp folder | your AI client's sandbox blocks PC commands; Titan is not at fault; a refused connection to the agent's local page alone is not this signature: it also occurs when the agent is stopped or unreachable, and the collector then records "agent-not-responding" | PC03 |

### PC01 — Two or more agent processes run
Signal: check `agent_single_instance` `fail`; two agent lines in the process list (F7) that are not the `--internal-tunneld-runner` line.
Seen on: any
Cause: a second agent was started, or a restart left the old one running. The tunnel runner line is not a duplicate.
You fix it:
1. Read the process list (F7) and `get_host_deps` once; confirm two real agent lines.
2. F6 running-work check, then one clean stop (F8) and one start (`devices/offline-or-flapping` step 2).
3. Read the process list again: exactly one agent line.
Ask a person when: F8 is refused or the second agent stays — the user quits it from the tray icon (F1). Never stop one by its name.

### PC02 — Screenshots unavailable: another program holds port 9001
Signal: agent log "screenshot-sidecar.reclaim-foreign-holder" with blocker "port_occupied_unhealthy", usually with `vision_unavailable` on the first step of every run (that code alone does not show it).
Seen on: any
Cause: the agent frees its own left-over screenshot process by itself; this log means it judged the holder of port 9001 not its own, so another program holds the port.
You fix it:
1. Read only who holds port 9001: `Get-NetTCPConnection -State Listen -LocalPort 9001` (Windows), `lsof -nP -iTCP:9001 -sTCP:LISTEN` (macOS), `ss -ltnp 'sport = :9001'` (Linux).
2. The agent frees its own left-over by itself; this log means another program holds the port. Tell the user that program's name and process id (from step 1) and ask them to close it. Never stop it yourself.
3. Start the agent if it is not running (`devices/offline-or-flapping` step 2), then `get_host_deps`: the screenshot row turns ok.
Ask a person when: always, the user closes the program that holds the port; still blocked after the program was closed and the agent restarted — the zip (`devices/collect-logs`).

### PC03 — Your own AI client's sandbox blocks the PC commands
Signal: a command you ran returns "The network address is invalid." (a scheduled-task query), "Access to a CIM resource was not available to the client" (a process or service query), or "Access is denied. (os error 5)" on the client's own temp folder. A refused connection to the agent's local page alone is not enough: the agent may be stopped (CON04 in `cases/agent-connection`).
Seen on: Windows, clients that run in a sandbox
Cause: the client's own sandbox, not Titan: it blocks every terminal step of F3 and F7 while it is on.
You fix it:
1. Recognise the signature; do not retry the same command and do not read it as a Titan or PC fault.
2. Tell the user once, in plain words: "I need permission to run commands on your computer for this fix. Please allow it, or switch this assistant to full access for now."
3. Or give the user the one exact line to run (F2 step 4) and read the result back with the typed tools.
Ask a person when: always — only the user can change the client's access; if they decline, give the exact line and continue with the typed tools.
