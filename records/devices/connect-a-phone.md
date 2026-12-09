---
id: devices/connect-a-phone
kind: workflow
title: "Connect a new iPhone"
summary: "Read for: connect a new phone, add device, set up phone, install agent, pair"
tools: ["list_devices", "device_detail", "get_host_deps", "get_device_summary"]
links: ["devices/agent-update", "devices/automation-bridge", "devices/fix-on-the-pc", "devices/index", "devices/offline-or-flapping", "devices/phone-not-detected", "devices/usb-service-windows"]
---
# Connect a new iPhone

You drive this. You install and check everything on the PC yourself; the user does only what only they can: approve the
administrator prompt, click in the web app and the agent's window, and touch the phone. Give one step, check, then the
next. The shared rules F1–F8 are in `devices/fix-on-the-pc`.

## 1. Install the Titan PC Agent (you; the user approves the prompt)
Ask once whether this is the computer the phones will plug into (F3: `get_host_deps` shows no hostname before pairing);
run nothing until the user says yes. Then do G1 from `devices/agent-update` yourself: read the agent's own update state,
read the verified release record (`/v1/public/agent-release`), download the installer, check its size and SHA-256
(a mismatch is refused), run it elevated, start the agent, and confirm the version from the agent's own page
(`GET <base>/api/status`). That first-install check is not a fix round. The user only approves the prompt and, on
Windows, clicks through the installer's window. No terminal on that PC, or no download there: the user takes the
**Download for** button for their system in the web app (**PC Agent** → **Download and open the PC Agent**; **Download PC Agent** is the button on the Devices page's agent-update notice), with the same steps.
- **Windows:** the installer's last screen has **Launch Titan PC Agent now** ticked; the agent may already be open, so
  read the process (F7) before you start another copy. (Windows 10 or newer, 64-bit.)
  The agent opens no black windows: it sits as a small Titan icon in the taskbar tray (it may be hidden behind the
  **^** arrow). Double-click the icon to open the agent page; right-click it for **Open** and **Quit agent**. It also
  starts by itself in the tray when the user signs in to Windows — the checkbox **Start PC Agent when I sign in to
  Windows** on the agent page turns that off.
  If an older Titan PC Agent is running, the installer stops it first. If it says it could not confirm the previous
  agent is fully stopped, nothing was replaced: stop the agent the clean way (F8) and run G1 again.
  If the installer stops with a message about the "tunnel diagnostics folder", nothing was installed: the person
  who administers that PC must fix the permissions of `C:\ProgramData\Titan`, then you run G1 again.
  **Required on every Windows PC, once:** Windows cannot see an iPhone without **Apple Mobile Device Support**. A fresh
  Windows has no such service and the Titan installer does not include it, so no phone ever appears until it is
  installed. Do it yourself right after the installer, before pairing: `devices/usb-service-windows` (the user
  approves the administrator prompt).
- **Mac:** the `.pkg` installs the agent; open the Titan app from Applications yourself if it is not running.
  (Apple silicon, macOS 11 or newer.)
- **Linux:** no installer is published. Say so, and: "Ask whoever gave you Titan for the Linux install and start
  method." There is no confirmed self-service Linux installer — do not invent one.

## 2. Pair the PC with the account (the user's clicks; you check)
1. "In Titan, open **PC Agent** in the left menu. At **Get a pairing code** click **Get it now**." (After an expired or
   lost code the button is **New code** or **Get code**.)
2. "Copy the code into the agent's pairing screen and click **Confirm** once." The code is shown only once.
3. "Wait — don't make a new code while it is connecting."
You check after each click: `get_host_deps` and `list_devices` until the report is fresh. **Status** on that page moves
from "Not connected" to "Connecting" ("Waiting for PC Agent…") to "Connected".
- Agent says **"Paired — relaunch to finish"**: "Click **Quit agent**." Then you start the agent again
  (`devices/offline-or-flapping`, one copy only). Don't make a new code.
- The PC Agent page says **"Offline"** (Home says **"Disconnected"**): the pairing still exists but the agent is disconnected →
  check the local process (F7) before deciding whether to start it (`devices/offline-or-flapping`).
- Only one computer can be linked to an account. A new code on a paired account (**Change computer**, then
  **Replace**) ends the old computer's pairing at once — never do it "to refresh".

## 3. Plug in the phone and add it (the user's clicks and touches; you check)
1. "Connect the iPhone directly with a USB data cable (not a hub, not a charge-only cable). Unlock it." You read
   `list_devices` / `device_detail` after it; no phone → `devices/phone-not-detected`.
2. "In Titan, open **Devices**, click **Add phone**, click your iPhone under **Available on this computer**, then
   **Connect and request setup**." First say that this sends the phone to a Titan manager for review and that the
   request cannot be taken back in the app (removing the phone does not stop it), and get a yes. If the phone is
   already in the Devices list, skip this. A saved phone can still have an unconfirmed or refused setup request: the add
   flow can offer **Retry setup request**, tell the user to open the phone in **Devices** and tap **Request setup** after
   leaving the page, or send them to Titan support. A plugged-in phone is never added by
   itself. Adding a phone does not start a run. "Update PC Agent first" → `devices/agent-update` (you do it).
   "Phone limit reached" → the user changes the plan in **Settings → Billing** or removes a phone.
3. "If it asks **Trust This Computer**, tap **Trust** and enter the passcode." Trust is the user's touch on the phone.
   In Titan, "click **Retry** after that if it asks."
4. "Open **Settings → Privacy & Security → Developer Mode**, turn it on and confirm." It cannot be turned on remotely.
Finish the phone's first-time setup screens before this if needed.

## 4. Watch it become ready (you)
`list_devices` / `device_detail` until the phone shows fresh and ready. On the way it passes USB → trust → tunnel →
automation bridge → ready. If it stops on one of them for more than a few minutes, open the matching page from
`devices/index` and fix it yourself. One stop is normal for a new phone: until Titan has approved and prepared it,
**WDA app** on its page can say **Not assigned** and show the setup steps; while a setup request is pending, the card
shows an approval or setup-phase badge instead, even though the build is still unassigned. That can take a day or more
(`devices/automation-bridge` step 3).

The **Add device** page in the web app is not a setup wizard (it says "Device setup unavailable") — never send the
user there to connect a phone.
