---
id: rules/devices-tunnel-folder-admin-fix
kind: rule
title: "Installer stops on the tunnel diagnostics folder: admin fixes permissions"
summary: "Read for: tunnel diagnostics folder, installer stops on Windows, ProgramData Titan permissions"
rule:
  groups: [devices, asking]
  level: text
  source: "devices/connect-a-phone.md:31"
---
## Do
- When the Windows installer stops on the tunnel diagnostics folder, have the PC's administrator fix the permissions of C:\ProgramData\Titan.
- Then run the install step (G1) again yourself.
## Why
- The installer cannot continue without write access to that folder, and only an administrator can grant it.
