---
id: devices/connect-a-phone
audience: both
intents: [connect a new phone, add device, set up phone, install agent, pair]
tools: [list_devices, device_detail, get_host_deps, get_device_summary]
---
# Connect a new iPhone

You can only watch progress. The user does every step on their PC and phone. Give one step, wait, check, then the next.

## 1. Install the Titan PC Agent (user)
In Titan, **PC Agent** → **Download and open the PC Agent** offers the download for the user's computer. If the page
shows no download, the user takes the installer from whoever gave them Titan.
- **Windows:** "Run the Titan installer and approve the administrator prompt. On the last screen leave
  **Launch Titan PC Agent now** ticked, or open **Titan PC Agent** from the Start menu." (Windows 10 or newer, 64-bit.)
  The agent opens no black windows: it sits as a small Titan icon in the taskbar tray (it may be hidden behind the
  **^** arrow). Double-click the icon to open the agent page; right-click it for **Open** and **Quit agent**. It also
  starts by itself in the tray when the user signs in to Windows — the checkbox **Start PC Agent when I sign in to
  Windows** on the agent page turns that off.
  If an older Titan PC Agent is running, the installer stops it first. If it says it could not confirm the previous
  agent is fully stopped, nothing was replaced: "Quit the agent from its tray icon (or restart Windows), then run the
  installer again."
  If the installer stops with a message about the "tunnel diagnostics folder", nothing was installed: the person
  who administers that PC must fix the permissions of `C:\ProgramData\Titan`, then run the installer again.
  **Required on every Windows PC, once:** Windows cannot see an iPhone without **Apple Mobile Device Support**. A fresh
  Windows has no such service and the Titan installer does not include it, so no phone ever appears until it is
  installed. Ask for it right after the installer, before pairing: "Open PowerShell **as Administrator** and run
  `winget install --id Apple.AppleMobileDeviceSupport --accept-package-agreements --accept-source-agreements`, then
  `sc.exe start "Apple Mobile Device Service"`." Details and the check: `devices/usb-service-windows`.
- **Mac:** "Run the Titan `.pkg` installer, then open the Titan app from Applications." (Apple silicon,
  macOS 11 or newer.)
- **Linux:** if the page offers no Linux download: "Ask whoever gave you Titan for the Linux install and start method." There is no confirmed self-service
  Linux installer — do not invent one.

## 2. Pair the PC with the account (user)
1. "In Titan, open **PC Agent** in the left menu. At **Get a pairing code** click **Get it now**." (After an expired or
   lost code the button is **New code** or **Get code**.)
2. "Copy the code into the agent's pairing screen and click **Confirm** once." The code is shown only once.
3. "Wait — don't make a new code while it is connecting."
**Status** on that page moves from "Not connected" to "Connecting" ("Waiting for PC Agent…") to "Connected".
- Agent says **"Paired — relaunch to finish"**: "Click **Quit agent**, then open the app again. Don't make a new code."
- The PC Agent page says **"Offline"** (Home says **"Disconnected"**): the pairing worked; the agent is not running → step 1's "open the agent" again.
- Only one computer can be linked to an account. A new code on a paired account (**Change computer**, then
  **Replace**) ends the old computer's pairing at once — never do it "to refresh".

## 3. Plug in the phone and add it (user, any OS)
1. "Connect the iPhone directly with a USB data cable (not a hub, not a charge-only cable). Unlock it."
2. "In Titan, open **Devices**, click **Add phone**, click your iPhone under **Available on this computer**, then
   **Connect and request setup**." First say that this sends the phone to a Titan manager for review and that the
   request cannot be taken back in the app (removing the phone does not stop it), and get a yes. If the phone is
   already in the Devices list, skip this. A plugged-in phone is never added by
   itself. Adding a phone does not start a run. "Update PC Agent first" → `devices/agent-update`. "Phone limit reached"
   → the user changes the plan in **Settings → Billing** or removes a phone.
3. "If it asks **Trust This Computer**, tap **Trust** and enter the passcode." In Titan, click **Retry** after that if
   it asks.
4. "Open **Settings → Privacy & Security → Developer Mode**, turn it on and confirm." It cannot be turned on remotely.
Finish the phone's first-time setup screens before this if needed.

## 4. Watch it become ready (you)
`list_devices` / `device_detail` until the phone shows fresh and ready. On the way it passes USB → trust → tunnel →
automation bridge → ready. If it stops on one of them for more than a few minutes, open the matching page from
`devices/index`. One stop is normal for a new phone: until Titan has approved and prepared it, **WDA app** on its page
says **Not assigned** and the page shows the setup steps. That can take a day or more (`devices/automation-bridge` step 3).

The **Add device** page in the web app is not a setup wizard (it says "Device setup unavailable") — never send the
user there to connect a phone.
