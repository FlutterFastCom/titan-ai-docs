---
id: devices/offline-or-flapping
kind: case
title: "Phones show offline, stale, or keep dropping"
summary: "Read for: phone offline, keeps disconnecting, flapping, agent offline, stale"
tools: ["get_host_deps", "list_devices", "device_detail"]
links: ["devices/collect-logs", "devices/connect-a-phone", "devices/device-states", "devices/fix-on-the-pc", "devices/phone-not-detected"]
outcome: procedure
first_step: "Compare get_host_deps and the phones' last report times. All phones stale or disconnected at once: look at the PC Agent before the phones, but check the process, the link and the report age before naming a cause."
---
# Phones show offline, stale, or keep dropping

You check and fix this yourself on that PC (F3); the shared rules F1–F8 are in `devices/fix-on-the-pc`.

1. **You:** compare `get_host_deps` and the phones' last report times. All phones stale or disconnected at once → look at the PC
   Agent before the phones, but check the process, the link and the report age before naming a cause: a running agent can lose its
   cloud connection, and a report can go stale while Titan still sees a connection.
2. **Is the agent running?** With a terminal on that PC, read the agent process (F7); on Windows ignore a line with
   `--internal-tunneld-runner`, which is the tunnel.
   - **Not running → start it, one copy only** (F6 first). An ordinary second launch exits while an agent is running (on macOS a new launch can take over a stale instance). Run it from the user's
     normal (not elevated) shell:
     - Windows (PowerShell): `Get-ChildItem "$env:ProgramData\Microsoft\Windows\Start Menu\Programs" -Recurse -Filter "Titan PC Agent.lnk" | Select-Object -First 1 | ForEach-Object { Invoke-Item $_.FullName }`
     - macOS: `open -a '/Applications/Titan Device Agent.app'`
     - Linux: start the agent the way it was set up.
   - **Running but offline →** read its status and live log (F7) for sign-in or network errors. Check the network with
     `Test-NetConnection <the Titan server your tools use> -Port 443` on Windows, or
     `curl -sS -o /dev/null -w '%{http_code}' https://<that server>/` on macOS and Linux. A sign-in error is
     `devices/device-states` (`auth_missing` / `auth_invalid`); the agent shows it as "repair_needed". Never make a new pairing code yourself: an explicit backend rejection retires the agent's credential and can leave the user to pair again (`devices/connect-a-phone` part 2), while ordinary network failures keep it.
3. **User:** "Keep the phone plugged in, unlocked and awake." If the network check fails, it shows only that Titan's server was
   unreachable from that PC at that moment: nothing separates the network, a VPN, a firewall or the server side, so do not blame the user's network, VPN or firewall; never change those settings yourself (F4).
4. **You:** look again. If one phone keeps flipping between online and offline while others are fine, check its USB
   (`devices/phone-not-detected` step 1).
5. Still dropping after these: `devices/collect-logs`.

**Restart the PC Agent** (every page that says "restart the PC Agent" means this): the clean stop in F8, then the start
line above, then read `get_host_deps` again. A running agent's start line alone does not restart it.

**No terminal on that PC:** ask the user to start the agent from the Start menu (Windows) or Applications (Mac), or the way
they were shown (Linux), and not to open a second one.

Never two agents on one computer, never a new pairing code, never one pairing shared by separate agent copies — the local instance lock normally stops a second launch on the same data folder. A
leftover lock file is not a problem to delete. If a pairing replacement is refused with `agent_pairing_changed`, the current connection is left intact: re-read the agent's state (`get_host_deps`) before interpreting the failure.
