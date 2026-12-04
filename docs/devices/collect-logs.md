---
id: devices/collect-logs
audience: both
intents: [send logs, collect logs, diagnostics, support, escalate]
tools: [get_host_deps]
---
# Collect the PC Agent logs on the user's Desktop

## When you build it
You build ONE zip on the user's Desktop yourself, without asking first, when:
- a phone or PC problem is still there after two failed rounds on the same problem; or
- a run failed and you did not fix it (`goals/fix-a-failed-run` step 6): build it before you finish, at the latest
  before your last answer in this conversation. A cause you named but could not remove counts as not fixed.

One zip covers everything before it: many failed runs are one zip. Build another only for a problem or a failed run
that came after the last zip.

Collect BEFORE any further
restart: old agent run logs are deleted oldest-first once all of them together pass a size budget, so a long or noisy
history can push out the run you need; the current run is always kept. The shared rules F1–F8 are in
`devices/fix-on-the-pc`; the folders are its F7 table.

Collecting logs NEVER stops, quits or kills the PC Agent.

## What goes in the zip
- the agent run logs (the F7 folder);
- on Windows, the tunnel service's own log folder `C:\ProgramData\Titan\DeviceAgent\logs\tunneld`;
- `agent-live-tail.txt`: always save `/api/logs?since=0` (the live tail of the current run) under that name;
- `system.txt`: the OS version, the agent version from `/api/status`, what was tried and when (with time zone), the
  failed runs it covers (run id, when, and the cause you named or "no recorded cause"), and every file you had to skip
  with the reason;
- `host-deps.txt`: each row's id, state and reason from `get_host_deps`, nothing else.

Never put in it: `agent-session.json`, the whole Titan folder, keys, tokens, pairing codes, passwords, screenshots.

## Windows (PowerShell, same PC — F3)
The running agent holds its current run log open, so copy each log with a shared read; if the read is refused, skip the
file and list it in `system.txt` with the reason (for example "held open by the running agent").

````text
$stage = Join-Path $env:TEMP ('titan-logs-' + (Get-Date -Format 'yyyyMMdd-HHmm'))
New-Item -ItemType Directory -Path $stage | Out-Null
$in = [IO.File]::Open($src, 'Open', 'Read', 'ReadWrite'); $out = [IO.File]::Create($dst); try { $in.CopyTo($out) } finally { $out.Dispose(); $in.Dispose() }
curl.exe --noproxy '*' --fail --max-time 5 -o (Join-Path $stage 'agent-live-tail.txt') "<base>/api/logs?since=0"
$zip = Join-Path ([Environment]::GetFolderPath('Desktop')) ((Split-Path -Leaf $stage) + '.zip')
Compress-Archive -Path (Join-Path $stage '*') -DestinationPath $zip
Add-Type -AssemblyName System.IO.Compression.FileSystem
[IO.Compression.ZipFile]::OpenRead($zip).Entries.Count
Remove-Item -LiteralPath $stage -Recurse -Force
````

Run the shared-read line once per file: `$src` is the log file and `$dst` its path inside `$stage`. Write `system.txt` and
`host-deps.txt` into `$stage` too. `<base>` is the address from F7 (`ui-url.txt`, else `http://127.0.0.1:47615`).

## macOS / Linux
Plain `cp` works on the logs. Put the files in a temporary folder (`stage=$(mktemp -d)`), then:

````text
curl --noproxy '*' --fail --max-time 5 -o "$stage/agent-live-tail.txt" "<base>/api/logs?since=0"
zip -q -j "$HOME/Desktop/titan-logs-$(date +%Y%m%d-%H%M).zip" <files>
unzip -l <the zip you just made>
rm -r "$stage"
````

On Linux use the folder that `xdg-user-dir DESKTOP` prints, when it prints one, instead of `$HOME/Desktop`.

## Check it, then tell the user
Verify the zip opens and lists the files (the entry count on Windows, `unzip -l` on macOS and Linux), delete the staging
folder, then say: "I saved <file>.zip on your Desktop. Send this file to your manager."

## No terminal on that PC
Name the folders and ask the user, once, to zip them and send the zip to their manager:

| system | folder | say |
|---|---|---|
| Windows | `%APPDATA%\titan-agent\logs\runs` | "Press **Win+R**, paste this path, press Enter, and zip the `.log` files." |
| Windows, phone connection problem | `C:\ProgramData\Titan\DeviceAgent\logs\tunneld` | "Press **Win+R**, paste this path, press Enter, and zip the files." |
| Mac | `~/Library/Application Support/titan-agent/logs/runs` | "In Finder choose **Go → Go to Folder**, paste this path, and zip the `.log` files." |
| Linux | `~/.local/share/titan-agent/logs/runs` | "Open this folder (show hidden files) and zip the `.log` files." |

The newest Windows log is locked while the agent runs and cannot be copied by hand: ask for the other files, and say the
newest one is skipped.

Ask them to add a note with their system (Windows/Mac/Linux), the agent version, when it happened (with time zone), what
they saw, and what was already tried. Never ask for the whole Titan folder or for passwords or passcodes, and don't ask
them to paste logs into this chat.
