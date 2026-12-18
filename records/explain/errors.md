---
id: explain/errors
kind: reference
title: "Errors in plain words"
summary: "Read for: error, failed, refused, not allowed, what does this error mean, why can't I"
tools: ["wait_seconds"]
codes: ["access_not_granted", "api_key_invalid", "api_key_route_forbidden", "mcp_rate_limited", "mcp_wait_rate_limited", "mcp_wait_busy", "strategy_authoring_disabled", "strategy_presentation_incomplete", "strategy_full_description_incomplete", "strategy_full_description_too_long", "strategy_step_card_incomplete", "strategy_tool_set_recapture_required", "run_inputs_missing", "invalid_resource_binding", "resource_row_not_found", "account_in_use", "resource_in_use", "device_not_ready", "phone_limit_exceeded", "device_trust_pending", "usb_detached", "screen_asleep", "tunnel_failed", "wda_not_ready", "snapshot_stale", "agent_disconnected", "strategy_access_revoked", "strategy_unavailable", "strategy_not_found", "bulk_conflict", "resource_timeout", "run_queue_draft_incomplete", "run_queue_limit_exceeded", "run_queue_worker_cap_exceeded", "run_queue_worker_device_unavailable", "user_proxy_dead", "publish_post_invalid", "payload_too_large", "retry_budget_exhausted", "phone_return_timeout", "mcp_body_too_large"]
links: ["build/5-run-it", "devices/agent-diagnostics", "devices/automation-bridge", "devices/index", "devices/installed-apps", "devices/tunnel-down", "explain/codes-auth", "explain/codes-batch-drafts", "explain/codes-batch-live", "explain/codes-run-email", "explain/codes-run-text-media", "explain/codes-run-tools", "explain/device-and-app-codes", "goals/fix-a-failed-run", "import/accounts", "import/posts", "recipes/tiktok-login", "tools/requests-and-retries"]
---
# Errors in plain words

A refusal answers `{status, error:{code, message}}`; `issues` is optional, and some refusals add diagnostics, conflicts or a
retry delay instead. When `issues` is there, read it — it points at the exact field. Never show
the code to the user; say the plain meaning and do the fix.

## Access and sign-in
| code | say | do |
|---|---|---|
| `access_not_granted` | "Your Titan access isn't active (or has expired)." | "Open Titan in your browser. It shows what you can do: choose a plan, request a plan, take the free-trial quiz, or message a manager." You cannot turn access on. While access is active, **Settings → User** shows its end as **Access until** |
| `api_key_invalid` (key wrong, revoked, replaced by **Recreate**, or not sent) | "My connection key to your Titan account no longer works." | ask them to open **Settings → MCP API keys**, press **Recreate** for the key this connection uses (or **Create key** when it is not in the list) and update your connection. A new key refused too: Titan support |
| `auth_profile_unavailable`, `auth_not_configured`, `api_key_unavailable` | — (temporary: Titan could not check the key just now, so it is not established that the key is fine; `auth_not_configured` belongs to the browser sign-in check, which also reports a failed lookup that way, not to the connection-key path) | wait and retry once; do NOT ask for a new key — a new key hits the same outage. Tell the user only if it persists |
| other `auth_*` | — | see `explain/codes-auth` for the exact meaning before asking the user anything |
| `api_key_route_forbidden` | — | this action isn't available through a key (often admin-only); don't retry |
| `strategy_authoring_disabled` | "Your account isn't allowed to build strategies yet." | an administrator must enable it; offer to run shared strategies meanwhile |
| `mcp_rate_limited` | (nothing unless long) | `wait_seconds` for `retryAfterSeconds` (split into ≤30 s waits), then continue |
| `mcp_wait_rate_limited` | (nothing unless long) | the wait itself was limited: let its `retryAfterSeconds` pass before you call `wait_seconds` again |
| `mcp_wait_busy` | (nothing) | what it means and when to wait again: `tools/requests-and-retries` |
| `mcp_body_too_large` | — | the request was rejected before it was dispatched because its body is too large: send a smaller one |

## Running
| code | say | do |
|---|---|---|
| `run_inputs_missing` | "It still needs <the account / post / text>." | ask for it or pick it, then start again |
| `invalid_resource_binding` | depends on the cause — the refusal does not say which | check in turn: a wrong pick (choose the user's own account / post of the right kind); an inbox Titan cannot use as saved (Gmail / Outlook / Yahoo with only a password — `import/accounts`); or the mailbox approval for this release is missing: approve it yourself, no question, only for a rule that reads that account's login code from the app it logs into — any other rule is the user's choice (`get_email_otp_consents` / `set_email_otp_consent`, `recipes/tiktok-login`) |
| `resource_row_not_found`, `resource_row_revision_conflict`, `resource_schema_version_mismatch` | "That <account> changed or was removed." | read it again and re-select |
| `account_in_use` | "That account is busy in another run." | wait, or use another account |
| `resource_in_use` | "Something this run needs is already in use." | read the resource information the refusal returns, then wait or pick another |
| `device_not_ready`, `snapshot_stale`, `agent_disconnected` | "Your phone isn't ready right now." | `devices/index` |
| `phone_limit_exceeded` | "You have more phones than your plan allows, so Titan won't start new work, and it stops unfinished work while you stay over the limit." | "Remove phones in **Devices** until you are within your plan, or change the plan in **Settings → Billing**." Then start again. If Titan says a phone is in a running queue, stop that batch in **Queues** first |
| `device_trust_pending`, `usb_detached`, `screen_asleep` | "Unlock the phone / plug it in / tap Trust." | then check again |
| `tunnel_failed`, `wda_not_ready` | "The phone connection isn't ready." | `devices/tunnel-down`, `devices/automation-bridge` |
| `strategy_access_revoked`, `strategy_unavailable`, `strategy_not_found` | "That strategy isn't available to you anymore." | ask the person who shared it, or pick another |
| `publish_post_invalid` | "The post isn't ready to publish (photos missing or too many)." | `import/posts` — 1–9 items |
| `retry_budget_exhausted`, `phone_return_timeout` | "The step kept failing / the phone didn't come back in time." | `goals/fix-a-failed-run` |

## Batches across phones
| code | say | do |
|---|---|---|
| `run_queue_draft_incomplete` | "The batch isn't fully set up yet." | the refusal does not say what is missing: read the draft and its run settings, set the missing piece (often the AI service), read the draft again, then finalize |
| `run_queue_limit_exceeded`, `run_queue_worker_cap_exceeded` | "That's more than one batch can hold." | split it or use fewer phones |
| `run_queue_worker_device_unavailable` | "One of the phones isn't available." | drop it or fix it (`devices/index`) |
| other `run_queue_*` with "changed" or "conflict" | — | something changed meanwhile: read the current state, then follow that code's row (`explain/codes-batch-live`, `explain/codes-batch-drafts`) |

## Saving content
| code | say | do |
|---|---|---|
| `bulk_conflict` | "Some of these already exist or changed — nothing was saved yet." | remove duplicates / re-read, send again |
| `resource_timeout` | (nothing) | a keyed write: resend the SAME batch with the SAME key; a read (for example the email-code consent list): just read again, it has no key |
| `payload_too_large` | — | send fewer items per batch |
| `user_proxy_dead` | "That proxy doesn't answer." | ask them to check it or pick another |
| `strategy_presentation_incomplete` (409, releasing) | (nothing — your own step) | the strategy page is not filled: each `error.issues` entry `missing_field` names one empty field (`description`, `fullDescription`, `estimatedMinutes`). Fill exactly those with `update_strategy_metadata` (`build/4-make-it-live`; English only), then send the SAME request again — same `strategyVersionId`, or the same fix-suggestion accept |
| `strategy_full_description_incomplete`, `strategy_full_description_too_long` (400, saving) | (nothing — your own step) | the full description at `/fullDescription/en` is blank or too long (at most 50,000 characters): write or shorten the English text and save again |
| `strategy_step_card_incomplete` (400, saving step cards) | (nothing — your own step) | a step card's English summary is blank: `error.issues` points at `/cards/{i}/text/en/summary`; write that summary and save the cards again |
| `strategy_tool_set_recapture_required` (409, saving, releasing or copying) | (nothing — your own step) | a step's tool set was sealed before Titan knew one of its tools, so that tool is unusable; `error.issues` names the step, the tool set version and the tool(s). Make a fresh version of that tool set with the same tools (`create_tool_set_version`), a new prompt composition version pointing at it, put the new `promptVersionId` on that step, then save and release again (`build/2-ai-steps`) |

## More codes, by area
Sign-in and keys: `explain/codes-auth` · setting up a batch: `explain/codes-batch-drafts` · a batch that exists:
`explain/codes-batch-live` · email codes inside a run: `explain/codes-run-email` · text, photo picker, music and
post inside a run: `explain/codes-run-text-media` · missing choices, tool slips, run-record faults:
`explain/codes-run-tools`.

## Phone, app and cause codes
Phone `guidance` codes, step replies such as `device_timeout`, `device_rejected`, `vision_unavailable`,
`app_catalog_unavailable`, and the closed failure causes on a failed phone action are in
`explain/device-and-app-codes`. App problems (not installed, two versions installed): `devices/installed-apps`.
What the PC Agent reported: `devices/agent-diagnostics`. A repeated `run_create_operation_conflict`: `build/5-run-it`.

Anything not listed: read `message` and `issues`, explain plainly, and never retry the same request unchanged more than
once. A refusal this guide does not list: use its own message and issues.
