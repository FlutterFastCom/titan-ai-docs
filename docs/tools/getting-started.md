---
id: tools/getting-started
audience: both
intents: [first steps, cold start, what the tools can do, roles, local files, preparation, order of calls, previews]
tools: [advance_run, create_and_start_queue, create_queue_draft, create_run, finalize_queue_draft, get_host_deps, get_media_library, get_user_run, list_devices, list_user_runs, play_run, preview_queue, probe_user_proxy, screen_latest_jpeg, screen_thumb_jpeg, start_queue, wait_seconds]
---
# Getting started with the Titan tools

Cold start.

(1) Same PC: when you run on the same PC as the agent you read/validate local files and absolute folders yourself and run the guide's fix commands yourself (`devices/fix-on-the-pc`); backend media tools return metadata/pins only. If you run elsewhere you cannot reach the PC: use `host_deps_action` and give the user the one exact step for the rest; for local file preparation use a trusted local AI/operator and never invent a cloud upload/download path.

(2) Setup: the user configures an LLM adapter once in the UI; MCP may use the existing permitted adapter reads but cannot create/configure adapters, pair agents, change settings or manage keys. Product access comes with a plan or a trial, which the user gets in the Titan web app; authoring capability is a separate grant; no self-service permission tool exists.

(3) Roles: a runner manages own resources/proxies/media and own run setups and queues on permitted exact releases. An author additionally uses guarded strategy/prompt-part/bundle/prompt-composition-preset/tool-set authoring; normal keys still cannot mutate foreign source. Tool schemas are identical and visible for both roles; listing and hints confer no permission. Strategy-preset execution setup is not prompt-composition preset authoring.

(4) Preparation: list_devices/get_host_deps with small device pages, inspecting freshness; prepare own resources/proxies and probe_user_proxy; for local media use an explicit absolute fallbackPath then read get_media_library back. Picker-only omission is unsuitable unattended. Inventory is supported media within the default 256-item/100-MiB limits, not an arbitrary filesystem listing. A 202 is acceptance; disconnected/unreadable/no-new-inventory is not success evidence.

(5) Execution: discover the permitted strategy/release and required exact setup/preset/resource pins; read requirements/options and prepare own values; preview_queue does not create; create_queue_draft with required initial values, then use the three queue-scoped option tools (queueId; driver required for driver/argument options), read the current revision, finalize_queue_draft to ready and start_queue only when wanted. create_and_start_queue is the explicit combined alternative. Global lists can include reserved devices; read choices are not reservations. Never substitute a current version for a pinned release/setup.

(6) After play_run/advance_run returns 202, read get_user_run/list_user_runs or queue status until actual state changes, with wait_seconds (integer 1..30) between polls; respect retryAfterSeconds, splitting longer delays into chunks. Waiting reserves no quota and proves no completion. Interrupted/uncertain unkeyed writes need current-state readback; only actual keyed receipts permit identical replay (create_run keeps its own bounded receipt, described on that tool).

(7) Previews: screen_thumb_jpeg is the cold preview; the first admitted call only warms the existing bounded thumbnail and may truthfully return screen_frame_absent (no frame, not a JSON parse failure). Then read device status and retry the read with wait_seconds, at most 12 reads within 120 seconds, stopping at the first image or a known missing/disconnected/unready precondition; on budget exhaustion report unconfirmed and stop. screen_latest_jpeg reads the existing full-frame cache and never warms: use it when a live viewer already streams, including when the thumbnail is absent meanwhile. No image width is promised. A frame needs a valid key, your ownership, the current agent session, an assigned ready WDA and an available local agent/phone; a disconnected producer yields no frame. Report frameAgeMs/frameState; a stale cached image is never proof of current readiness, and never call a stalled image or stale host snapshot live. Host fixes use `host_deps_action`; device repair, reset, erase, reprobe, host refresh and standalone chats are not key tools; existing strategy-step reset authority is unchanged.
