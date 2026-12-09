---
id: devices/tunnel-down
kind: case
title: "The phone connection (tunnel) is down — iOS 17 and newer"
summary: "Read for: tunnel, tunnel degraded, restart tunnel, ios 17, connection to phone failed"
tools: ["device_detail", "get_host_deps", "host_deps_action", "list_agent_diagnostics"]
links: ["devices/agent-diagnostics", "devices/agent-update", "devices/collect-logs", "devices/fix-on-the-pc", "devices/phone-not-detected"]
outcome: procedure
first_step: "Call device_detail and get_host_deps; USB and trust must be fine first (otherwise devices/phone-not-detected). Ask the user: \"Keep the phone plugged in, unlocked and awake.\""
---
# The phone connection (tunnel) is down — iOS 17 and newer

You see: USB attached and trusted, but the tunnel is not ready or failed. The web app may say "Tunnel degraded — needs
restart", "Fixing tunnel…" or "Tunnel isn’t working. Ask AI to fix it." You fix it yourself; the shared rules F1–F8 are
in `devices/fix-on-the-pc`.

1. **You:** `device_detail` and `get_host_deps`; USB and trust must be fine first (otherwise
   `devices/phone-not-detected`). **User:** "Keep the phone plugged in, unlocked and awake."
2. **Wait for Titan's own recovery.** It checks every few seconds and tries at most twice in five minutes, so give it
   about 2 minutes, then look again. `list_agent_diagnostics` may show `tunnel_start_failed` / `tunnel_proof_failed`: each entry is one
   failed start or proof, not proof that the recovery has used up its tries, so keep waiting until the 2 minutes are over;
   then go straight on if the tunnel is still down. On Windows the PC Agent also checks the tunnel service when it starts: it
   leaves a healthy one alone and starts one that is verified stopped. A Windows agent also has a separate, bounded stale-process recycle:
   it restarts its own tunnel service once when that service has been judged stale for about 2 minutes in a row, then needs a fresh 2 minutes
   before another try. That persistence check is distinct from the wait for the per-phone tunnel recovery.
3. **Typed fix, on every system:** `host_deps_action` for tunneld with restart (or with start when the row shows it
   stopped), after the running-work check (F6). Read again.
4. **Still down, with a terminal on that PC (F3):**
   - **Windows:** read the task and the tunnel logs (F7). "Task cannot be found" means Titan is damaged: reinstall per
     `devices/agent-update`. If it never came up right after an install or update, reinstall the same way (the installer
     recreates the protected log folder the tunnel service needs). Run `schtasks /run /tn "\DeviceAgent\Tunneld"` only
     when the query shows the task is not running. A registered task alone does not make running it the supported fix: the typed paths still refuse a task that has drifted from the installed definition, and a listener that is foreign or stale.
   - **Linux:** `sudo -n /usr/bin/systemctl restart titan-tunneld.service` (F5, F6). If the unit is missing, run the
     Setup line that `get_host_deps` lists for tunneld, through F5.
   - **macOS:** there is no terminal fix; the typed action in step 3 is the only one.
5. **No terminal on that PC:** give the user the one exact line (F2), then read again. macOS has no such line: use the typed action in step 3 and read the result.
6. **You:** read again; a started command is not a fixed tunnel — wait until the tunnel shows ready.
7. Two failed rounds: `devices/collect-logs` with the `tunnel` preset.
   `devices/agent-diagnostics` may name the failing step. Don't keep restarting.

Never start a tunnel or Python by hand, and never run `schtasks /end` on Titan's task (F4).
