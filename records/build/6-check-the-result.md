---
id: build/6-check-the-result
kind: workflow
title: "Step 6 — watch the run and read what happened"
summary: "Read for: did it work, what happened, why did it fail, show the run, transcript"
tools: ["get_user_run", "list_activity", "list_user_run_passes", "list_user_run_steps", "read_run_transcript", "wait_for_run", "wait_seconds"]
codes: ["transcript_changed"]
links: ["build/7-improve-it", "goals/fix-a-failed-run"]
---
# Step 6 — watch the run and read what happened

- Progress: `wait_for_run` (answers when the status changes; send `since` from its previous answer), `get_user_run`
  for the details. Tell the user milestones, not every change: "Logging in… done. Uploading the photos now."
- Which step, which attempt: `list_user_run_passes`, `list_user_run_steps`; the activity feed: `list_activity`.
- What the AI saw and did (full when you own the whole strategy chain or every piece you do not own is a READ release you may run; a granted administrator can also read the full transcript of a run they own, even when the strategy belongs to someone else): `read_run_transcript` with the step attempt's chat ID,
  page with `nextCursor` until null; on `transcript_changed` start again without a cursor. A screenshot of a moment:
  `get_user_message_screenshot`.
- A failed run answers with a safe diagnosis (`failureClass`, `lastStepFailure`, `lastCommandFailure`): read it first,
  details in `goals/fix-a-failed-run`.
- A green run is not proof every repetition worked (a loop is done when one pass succeeded) — check the passes.
- Never repeat passwords, codes or account data you find in a transcript.

When reporting a failure, say: which step, what the phone showed, the likely cause, and the fix you are making now (`build/7-improve-it`): a failure is not where you stop.
Then follow `build/7-improve-it` (builders) or `goals/fix-a-failed-run` (everyone).
