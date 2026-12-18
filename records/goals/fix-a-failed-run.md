---
id: goals/fix-a-failed-run
kind: workflow
title: "A run failed — find out why and fix it"
summary: "Read for: run failed, why did it fail, error, stopped, it did not work, broken"
tools: ["wait_for_run", "wait_for_queue", "list_agent_diagnostics", "list_device_apps", "list_user_runs", "get_user_run", "list_user_run_steps", "list_activity", "read_run_transcript", "device_detail", "get_device_screen", "device_action", "clone_strategy_release", "suggest_strategy_fix"]
links: ["build/5-run-it", "build/6-check-the-result", "build/7-improve-it", "devices/agent-diagnostics", "devices/collect-logs", "devices/control-the-phone", "devices/fix-on-the-pc", "devices/index", "devices/installed-apps", "devices/offline-or-flapping", "explain/codes-run-tools", "explain/device-and-app-codes", "explain/errors", "goals/run-at-scale"]
---
# A run failed — find out why and fix it

1. `list_user_runs` → the run → `get_user_run` and `list_user_run_steps`: which step failed, on which attempt.
2. Did it even start? A refusal before start (inputs, phone not ready, access) → `explain/errors` and the run's
   fix list in `build/5-run-it`. Phone problems → `devices/index`.
3. Failed during a step: `list_activity`, `get_user_message_screenshot` for what the phone showed then (a stored
   picture — for what it shows NOW use `get_device_screen`); `read_run_transcript` for
   what the AI tried — full when you own the whole strategy chain or every piece you do not own is a READ release you may run; a granted administrator can read the full
   transcript of a run they own, even on someone else's strategy (`build/6-check-the-result`).
   A failed run's detail also carries a safe diagnosis — read it before guessing:
   - `failureClass`: `inputs` (a setting, account, AI service or proxy is wrong; `input` says which kind and field),
     `strategy` (the steps need a fix), `platform` (a Titan or phone-side fault), `unclear`. Its `code` can be
     `ai_action_limit` (one AI reply sent too many actions; it does not say the whole step's action budget ran out) or `executor_retry_exhausted` (Titan gave up after repeated
     recovery tries; `executorRecovery` shows the count, at most 3).
   - `lastStepFailure`: where the last failed attempt stopped (a recognised reason and a closed failure label).
   - `lastCommandFailure`: the most recent failed phone command with its `cause` and `stage`
     (`explain/device-and-app-codes`). It is evidence only: a later action may have recovered from it, so do not call
     it the root cause. Phone causes: `devices/agent-diagnostics` (what the PC Agent itself reported), app causes:
     `devices/installed-apps`.
4. Tell the user in one plain line what happened ("It stopped while uploading the 2nd photo — TikTok showed a 'Save
   draft?' popup it didn't expect.") and fix it yourself now, without asking:
   - phone state (wrong app open, old popup) → look at its screen and close the popup or app yourself
     (`devices/control-the-phone`); a locked phone is the user's step: "Unlock the iPhone, then I'll run it again";
   - missing or wrong content → fix the account/post, then rerun;
   - the strategy's instructions → the user's own: `build/7-improve-it`, no question; someone else's: copy the release
     it ran with `clone_strategy_release` (its author must have made that release readable: `isReadable` in
     `list_releases`), fix the copy (`build/7-improve-it`) and run the copy, all without asking; then tell the user
     they can offer the fix to its author (`suggest_strategy_fix`). A release that is not readable: tell the user it
     needs a fix by the person who made it and exactly what to report.
   - the run has a refusal code → it names the cause, also when the class is `platform` or `unclear`:
     `phone_limit_exceeded` = the account has more phones than its plan allows, so Titan stopped the run ("Remove phones
     in **Devices** until you are within your plan, or change the plan in **Settings → Billing**; then run it again");
     `retry_budget_exhausted` = Titan gave up after repeated recovery tries (`executor_retry_exhausted` above; the
     Desktop zip, step 6); `phone_return_timeout` = the phone did not come back in time (`devices/offline-or-flapping`);
     `strategy_access_revoked`, `strategy_unavailable`, `run_inputs_missing`, `invalid_resource_binding`,
     `resource_row_not_found`, `resource_row_revision_conflict`, `resource_schema_version_mismatch` → `explain/errors`;
     any other → `explain/codes-run-tools`.
   No refusal code explains it and the class is `platform` / `unclear`: say plainly that Titan has no recorded cause,
   read the phone and PC evidence and fix what you can (`devices/fix-on-the-pc`). Plan changes and removing phones
   stay the user's decisions, with confirmation. Never guess a cause.
5. Never just retry the same run unchanged more than once. A step marked as posting must not be repeated before you
   checked whether it already posted. After your fix, run it again and watch it to the end (`wait_for_run`; a batch: `goals/run-at-scale` steps 6–7). Repeat fix and run until it passes, with at most 3
   materially different fixes for one failure. Stop only when the next step is the user's, the same failure came back unchanged after your fix, step 6
   applies, or the goal is done.
6. Build the Desktop zip (`devices/collect-logs`) before you finish, without asking first, only for a failed run you
   could not fix whose cause is not removable on the user's side. That covers:
   - class `platform` or `unclear` with no refusal code that names a user-side fix;
   - a failure with no recorded cause;
   - `retry_budget_exhausted` / `executor_retry_exhausted`;
   - a cause you named, removed on the user's side, that came back on the next run (a screen left over from another
     app, a dropped AI connection, a check before sending that keeps failing).
   A cause the user can remove — a wrong input (`inputs`), their own strategy's instructions, a touch on the phone,
   their plan or phones — gets your fix from step 4 and no zip. So does a shared strategy, fixed in your copy or by its author.
   Separately, a PC or phone-connection problem you fixed yourself also gets the zip, with what you found and what you
   fixed (`devices/collect-logs`).
   A run is fixed only when you changed its cause and a later run of the same strategy on that phone got past the point
   where it failed.
   The zip carries only the PC's logs plus the failed runs' ids and times in its request line. Never download
   screenshots, transcripts, or run, strategy or device data for it unless the manager explicitly asked for that item
   (`devices/collect-logs`).
   One zip covers every failed run before it, however many; build another only for a run that failed after it.
   A run stopped by `phone_limit_exceeded`, `strategy_access_revoked`, `strategy_unavailable`, `run_inputs_missing`,
   `invalid_resource_binding` or a `resource_*` code needs no zip: the PC logs hold nothing about those.
