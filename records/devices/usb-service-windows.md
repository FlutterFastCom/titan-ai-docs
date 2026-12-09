---
id: devices/usb-service-windows
kind: case
title: "Windows: the Apple USB service"
summary: "Read for: windows usb, apple mobile device service, usbmux, itunes driver"
applies:
  os: ["windows"]
tools: ["device_detail", "get_host_deps"]
links: ["devices/collect-logs", "devices/fix-on-the-pc", "devices/phone-not-detected"]
outcome: procedure
first_step: "Read get_host_deps (the amds row) and Get-Service -Name 'Apple Mobile Device Service' on that Windows PC, then fix the case you find: absent, stopped, or running while the phone is not seen."
---
# Windows: the Apple USB service

Windows talks to iPhones through Apple's "Apple Mobile Device Service". A fresh Windows does not have it and the
Titan installer does not include it: it is a required one-time setup step on every Windows PC. Missing or stuck → no
phone appears, ever. You fix it yourself, in PowerShell on that Windows PC (F3), with the administrator prompt launched
by you (F5); the shared rules F1–F8 are in `devices/fix-on-the-pc`.

1. **You:** read `get_host_deps` (the `amds` row) and `Get-Service -Name 'Apple Mobile Device Service'`. Three cases:
   - **Absent** (the service is not found; the `amds` row is not ok): run
     `winget install --id Apple.AppleMobileDeviceSupport --accept-package-agreements --accept-source-agreements`, then
     `sc.exe start "Apple Mobile Device Service"`, both through F5.
   - **Stopped:** run `sc.exe start "Apple Mobile Device Service"` through F5.
   - **Running, but the phone is not seen:** once, `Restart-Service -Name 'Apple Mobile Device Service' -Force` through
     F5, after the running-work check (F6). Ask the user to unplug and replug the unlocked phone.
2. **Verify:** the service status prints `Running`, `Get-NetTCPConnection -State Listen -LocalPort 27015` shows a
   listener, and the phone appears (`device_detail`).
3. `winget` is not recognized: open App Installer in the Microsoft Store with
   `Start-Process 'ms-windows-store://pdp/?productid=9NBLGGH4NNS1'` and ask the user to press Install there; then run
   step 1 again.
4. Still not detected after two rounds: `devices/collect-logs`. Restart the computer only with a reason you tell the user
   and after the user's yes, then ask them to replug the unlocked phone.
5. **No terminal on that PC:** give the user the one exact line above to run in PowerShell **as Administrator**, then
   read again.

Notes: use `sc.exe`, never bare `sc` in PowerShell (it means something else there). Never suggest the Microsoft Store
**Apple Devices** app (`9NP83LWLPZ9K`): it does not register this service, so the `amds` row can never turn ok with it.
Never install iTunes, Python or any other driver package instead.

On Linux and Mac: `devices/phone-not-detected`.
