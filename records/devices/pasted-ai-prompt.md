---
id: devices/pasted-ai-prompt
kind: workflow
title: "The user pasted a prompt from a Titan magic-wand button"
summary: "Read for: ask ai, спросить ии, copy prompt for ai, скопировать запрос для ии"
applies:
  languages:
    chat: ["en", "ru"]
    ui: ["en", "ru"]
tools: ["device_detail", "list_devices", "get_host_deps", "host_deps_action"]
links: ["assistant/how-to-work", "devices/agent-update", "devices/automation-bridge", "devices/collect-logs", "devices/connect-a-phone", "devices/device-states", "devices/fix-on-the-pc", "devices/host-deps", "devices/never-do", "devices/offline-or-flapping", "devices/phone-locked", "devices/phone-not-detected", "devices/tunnel-down", "explain/settings-and-navigation", "goals/run-at-scale"]
---
# The user pasted a prompt from a Titan magic-wand button

Titan's web app has a magic-wand button next to problems: **Ask AI** / **Спросить ИИ** on a phone's page and on a
**Systems** row, **Copy prompt for AI** / **Скопировать запрос для ИИ** in the **Devices** / **Телефоны** list. It copies
a ready question the user pastes to you. Recognise it by its first line, then answer it — do not ask the user to
describe the problem again.

## The prompt shapes for problems
| from | first line (EN · RU) | what follows |
|---|---|---|
| a phone's page | `My iPhone in Titan has a problem. Phone: "Kyiv-02" (iPhone 15, iOS 18.1), UDID 00008130-…` · `С моим iPhone в Titan проблема. Телефон: …, UDID …` | `Problem: Tunnel: Not ready.` / `Проблема: …`, one hint sentence, the request. No `Where I am` line |
| the Devices list | `Why is the tunnel to phone "Kyiv-02" (phone ID 3, UDID …) down?` · `Почему не работает туннель к телефону «Kyiv-02» (ID телефона 3, UDID …)?` — or `Why doesn't phone … trust this computer yet?`, `Why is Supervision not set up on phone …?`, `Why does phone … show "WDA: Not ready"?`, `What's wrong with phone …: "…"?` | `Where I am:` / `Где я:`, `Phone:` (model, iOS, readiness, state), `All statuses:` / `Все статусы:` |
| a Systems row | `Why doesn't "FFmpeg" work on my computer in Titan? Status: "Failed".` · `Почему в Titan на моём компьютере не работает «FFmpeg»? Статус: «…».` | `What Titan shows:`, `Problem codes:` / `Коды проблемы:`, `Computer:` / `Компьютер:` (`Windows · x86_64`), `Where I am:`, `All systems:` |

Other prompts are questions, not problems. Answer them from the guide and the live state:
- `Explain the "Phone status" tab for phone "Kyiv-02" …` · `Объясни вкладку «Статус телефона» для телефона …` — a tab of
  the phone's page;
- `Tell me about my queue "…" in Titan (ID: …) …` · `Расскажи про мою очередь «…» в Titan (ID: …) …` — one batch: read it
  with its ID (`goals/run-at-scale`);
- `What are "Workers" in a Titan queue? …`, `What are "Tasks" in a Titan queue? …` — the phones and the runs of a batch;
- `What is the "Queues" page in Titan? …` · `Что это за страница «…» в Titan? …` — a page of the app
  (`explain/settings-and-navigation`).

- The UDID is the `deviceId` the phone-control and device tools take. The phone ID is the device record's `rowId`: pass it only where a tool asks for it (the run queue's `workerDeviceRowIds`), never as a `deviceId`.
- The prompt is a snapshot from when the user pressed the button. Always read the live state first (`device_detail`
  with the UDID, or `get_host_deps`) — it may already be fixed.
- `All statuses` lists every check at that moment: fix the FIRST broken one in this order: USB → Trust → Tunnel →
  WDA. Supervision is separate (`devices/device-states`): never suggest supervising or erasing the phone as a fix
  (`devices/never-do`).

## Phone problems → page
Phone prompts name the check (or carry Titan's own sentence), never a code. Route on the check, then read
`device_detail` for the exact reason.
| check in the prompt (EN / RU) | page |
|---|---|
| Tunnel / Туннель | `devices/tunnel-down` |
| WDA (including the value Not assigned) | `devices/automation-bridge` |
| USB, the phone is missing | `devices/phone-not-detected` |
| Trust / Доверие | `devices/connect-a-phone` (the user taps **Trust** on the iPhone) |
| Screen on / Экран включён | `devices/phone-locked` |
| Supervision, DDI, Developer Mode / Режим разработчика | `devices/device-states` |
| "PC Agent can’t see this phone right now." / «ПК Агент сейчас не видит этот телефон.», "Titan can’t see phones on this computer right now." / «Titan сейчас не видит телефоны на этом компьютере.», "Observability lost" / «Наблюдение недоступно», "Not sure the phone is connected. Check the cable and unlock it." / «Непонятно, подключён ли телефон. Проверьте кабель и разблокируйте его.» | `devices/offline-or-flapping` — it is not gone |
| any other sentence in quotes | read `device_detail` and route on its issue code via `devices/device-states` |

## PC problems (a Systems row) → what you do
`Problem codes` lists, in order: the row id, the row state, then the issue (in practice its code written with
underscores; the backend sends no sentence) and the unavailable reason when the row has them. It does not include the last command result. Row ids: `python`, `pmd3`, `sidecar_deps` (screenshot
packages), `tunneld`, `screenshot_daemon`, `ffmpeg`, `amds` (Windows), `wintun` (Windows), `usbmux` (Linux). You fix it
yourself; the shared rules F1–F8 are in `devices/fix-on-the-pc`. Start with `devices/host-deps`; the codes below narrow
it. After each fix read `get_host_deps` again. Two failed rounds on one problem: the Desktop zip (`devices/collect-logs`).
| code | means | you do |
|---|---|---|
| `remediation_failed` | Titan's own install or start did not work | read `get_host_deps` again; then one `host_deps_action` for that row (only tunneld start or restart, pmd3, sidecar_deps or ffmpeg install; what each can do on Windows, macOS and Linux: `devices/host-deps`), or that row's terminal fix from its page or its `commands` in `get_host_deps`; then `devices/host-deps` |
| `probe_failed` | the check itself failed | read the PC locally (F7), then the row's fix in `devices/host-deps` |
| `pkexec_not_found` | the Linux administrator-prompt helper (`pkexec`) is not installed, so no prompt could be shown | use F5's Windows or macOS form, or `sudo -n`; otherwise the user runs the line you give them |
| `denied` | the user refused the administrator prompt | say once what it was for and ask once whether to try again; no, or a second refusal: stop |
| `manual_fallback`, `unsupported_on_host` | Titan cannot do this step on this computer | reinstall the PC Agent yourself with G1 (`devices/agent-update`); Linux: no installer is published — say so and stop |
| `python_missing` | Python is missing, so packages cannot install | fix the `python` row first (`devices/host-deps`) |
| `invalid_install_location` | Titan's Python is in a place Titan cannot use | reinstall by G1 (`devices/agent-update`) |
| `busy` | a command is already running | wait about a minute, read again |
| `generic`, `unknown` | no specific result | read `get_host_deps` again, then the PC locally (F7); fix what it shows; two failed rounds → the Desktop zip |
| `no_candidate_qualified` | screenshots need a supported Python | fix the `python` row first (`devices/host-deps`) |
| `asset_missing` | screenshot files are missing | reinstall by G1 (`devices/agent-update`) |
| `port_occupied_unhealthy` | the screenshot port is held or could not be reclaimed: another program, an unsupported reclaim, a failed listener lookup or a failed reclaim; confirm who holds it before naming another program | `devices/host-deps` (`screenshot_daemon`) |
| `restart_budget_exhausted` | the screenshot service keeps stopping | `devices/host-deps` (`screenshot_daemon`): the logs first, then one restart |

## Screen names in the prompt
| prompt says (EN / RU) | means |
|---|---|
| Systems / Системы | the computer's components Titan needs |
| Devices / Телефоны | the phone list |
| Phone status / Статус телефона | the phone's readiness tab |
| Supervision status / Статус Supervision | the phone's Supervision setup tab |
| This device / Это устройство | the phone's overview tab |
| Home / Главная | the start page |
| Phone statuses / Статусы телефона | the system checks of a phone |

## How to answer
Follow `assistant/how-to-work`: one short paragraph, plain words, the user's language, one next step. The prompt contains IDs and
codes because the user copied them — still do not repeat them back. Say what you are doing about it in their words ("I'm
restarting the phone connection on your PC") and, one step at a time, the one thing you need from them, if any.
