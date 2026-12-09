---
id: devices/phone-locked
kind: case
title: "The phone screen is locked or asleep"
summary: "Read for: phone locked, screen locked, asleep, after reboot, passcode"
tools: ["device_detail", "get_device_screen"]
links: ["devices/control-the-phone"]
outcome: procedure
first_step: "Check first: a fresh get_device_screen and device_detail (readiness, USB, Trust, tunnel). Unknown is not proof it is locked; ask the user to unlock only when it is confirmed locked or asleep."
---
# The phone screen is locked or asleep

You see: screen locked, asleep, or unknown (the web app: "The phone is locked." / "The phone screen is asleep.").
Unknown is not proof it is locked. A cached screenshot may be old — to see the screen now take a fresh one with
`get_device_screen` (`devices/control-the-phone`).

1. **You:** check first — a fresh `get_device_screen` and `device_detail` (readiness, USB, Trust, tunnel). A successful
   screenshot shows the Lock Screen or is black, or the phone reports `asleep`: it is confirmed. A fresh capture can also refuse
   (`device_screen_unavailable`, no image); that refusal alone proves nothing about the lock state, and no reported
   `locked` value exists. Unknown, or the screen shows
   a normal app or home screen: do not ask the user to unlock anything; follow whatever else is not ready.
2. **User, only when it is confirmed locked or asleep:** "Wake the iPhone and unlock it yourself, entering the passcode
   on the phone if asked. Leave it plugged in and tap Trust if it asks." Keep it awake while Titan checks it again.
3. **You:** look again (`get_device_screen`, `device_detail`) and follow whatever is still missing.

After a restart an iPhone must be unlocked by hand once — the user unlocks it themselves. NEVER type the phone's
passcode (even though a text-typing phone action exists) and never ask the user to tell you their passcode.
