---
id: goals/run-a-strategy
kind: workflow
title: "Run a strategy (own, shared or public)"
summary: "Read for: run strategy, start, run on my phone, use strategy, use shared strategy"
tools: ["wait_for_run", "wait_for_queue", "find_recommended_strategies", "find_strategies", "get_release", "get_strategy_run_readiness", "list_user_strategies", "list_releases", "get_release_run_inputs", "get_release_input_options", "list_user_presets", "create_strategy_preset", "list_devices", "list_adapter_options", "create_run", "play_run", "get_user_run", "wait_seconds", "get_device_screen"]
links: ["build/5-run-it", "build/6-check-the-result", "devices/control-the-phone", "devices/installed-apps", "goals/run-at-scale", "import/import-a-file"]
---
# Run a strategy (own, shared or public)

Rules for every run (they apply before the steps):
- Readiness = that strategy's own recent runs (`get_user_run` / run history). Never tell the customer something is "not proven"/"unproven" — `recipes/` labels are builder notes only.
- Read before asking: read the newest saved run settings (`list_user_presets`) and offer them as the default ("Belarus like last time?"). Do not ask for VPN country, captions or other settings you can read.
- A strategy whose author keeps its steps private (reading its steps is refused): run it as usual and describe it from
  its title and description. Say "the author keeps the steps private". Never try to read, guess or rebuild its steps.
- VPN country lives in the run settings (ExpressVPN on the iPhone). A saved proxy is only for the AI connection: never call it a VPN or offer it as one.
- Accounts: read recent runs; skip and warn about an account whose last login failed instead of picking it.
- Photos: never post screenshots, test files or obviously non-content files. If the media folder is mixed, ask which photos (by file name); do not pick from all files.
- First answer: at most 5 lines, no IDs or technical detail unless asked; ask short, specific questions.

1. Which strategy: `find_strategies` (the user's own, shared and public ones; a proven one from
   `find_recommended_strategies` wins a tie) or the one the user named
   (`list_user_strategies` for their own). More than one fits? Ask by name, not by ID. Keep the exact `releaseId`
   you checked from here to the run.
2. Saved run settings for it? `list_user_presets` — reuse them if they match what the user wants.
3. Otherwise: the `releaseId` from step 1 (or from `list_releases` when the user named the strategy) →
   `get_release_run_inputs` → for each choice
   `get_release_input_options`. Ask the user only for what is missing, in plain words ("Which account? Which post?").
   Missing content (no accounts saved yet) → `import/import-a-file`.
4. Phone: `list_devices` — a ready one; several ready → ask which, or offer a batch (`goals/run-at-scale`).
   `get_strategy_run_readiness` names, per phone, whether this strategy can start there and why not (for example it
   needs WDA and the phone has none).
   AI service: `list_adapter_options` (if there is exactly one, use it without asking).
5. Start it without asking, after the private test below when it posts: "Running '<strategy>' on <phone> with
   <account>." → `create_run`, then `play_run`
   (`build/5-run-it` has the exact shapes; for a shared/public strategy use the release form). If the answer to
   `create_run` is lost, read the run list first; if you must resend, reuse the same `operationId` with an identical body, within 24 hours (access is rechecked), so no second run starts; after that the same `operationId` can create a new run.
   Phone ready but the first step stops on the app ("TikTok is installed twice" / "not installed")? `devices/installed-apps`.
   A strategy that posts: before its first public run on a release, run one private test — its audience input set to
   the most private choice (Only me, «Только я»); if it comments, the test comments too — and check the real result on
   the account. Once that test passed, run it publicly without asking, at the volume the user asked for. No private
   choice in the strategy or the app: ask once before the first public post.
6. Watch with `wait_for_run` (a batch: `wait_for_queue`); report milestones and the result (`build/6-check-the-result`). No
   progress for a long time? Look at the phone's screen (`devices/control-the-phone`).
