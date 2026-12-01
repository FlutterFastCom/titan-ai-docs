---
id: devices/agent-update
audience: both
intents: [agent update, update required, agent stopped, agent not running, new version]
tools: [list_device_agent_updates, get_host_deps, list_devices]
---
# The PC Agent is stopped or needs an update

1. **You:** `list_device_agent_updates`. `update_required` = below the minimum: it must be updated. `advisory` = a newer
   one exists; fine for now. `complete=false` = Titan could not decide; don't conclude anything.
2. Agent not running → start it (`devices/offline-or-flapping` step 2). "Connection issue" on the **PC Agent** page only
   means Titan couldn't refresh the status — click **Check again**, don't change anything on the PC.
3. **Update (user):** "First let me collect the logs if something is wrong (`devices/collect-logs`). Then open the PC
   Agent's own page on that computer. If it offers **Update to** a newer version or **Update now**, click it and
   confirm. The agent closes; if it has not opened again after a few minutes, open it yourself." Updating stops
   everything the phones are doing: say so and get the user's yes first. No such button: "Use **Download PC Agent** in
   Titan if you see it, or **Download agent** on the agent's page, or get the current installer from whoever gave you
   Titan. Run it, open the agent again, and tell me when it shows connected." On Windows the installer stops the running agent by itself first; if
   it says it could not stop it, nothing was replaced: "Quit the agent from its tray icon (or restart Windows), then
   run the installer again."
4. Keep the existing pairing — an update does not need a new code.
5. **You:** confirm a fresh report and the new version.
