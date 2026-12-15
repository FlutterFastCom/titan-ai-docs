---
id: build/8-enter-the-library
kind: workflow
title: "Step 8 — put a proven release into the recommended library"
summary: "Read for: library, recommended, submit to library, prove a strategy, library entry, withdraw from library, admin review"
tools: ["create_release", "preview_authoring", "submit_library_entry", "list_library_entries", "withdraw_library_entry", "find_recommended_strategies"]
links: ["build/4-make-it-live", "build/5-run-it", "build/6-check-the-result", "build/tag-a-strategy", "goals/build-a-strategy"]
---
# Step 8 — put a proven release into the recommended library

The recommended library is what you and other assistants search FIRST (`find_recommended_strategies`). A release
gets in only with proof: a finished run of exactly that release that shows the result happened. Entering the library
shares nothing — a strategy stays visible only to whom it already was. Do this yourself, without asking, for every
release you built and tested.

## 1. Claim the result when you release
`create_release` takes `outcomeClaims` (1–4 clauses, the same shape as tags: `{service, action, surface, format?,
audience?}`). Claim exactly what a successful run changes, and tag the release with the same main clause
(`build/tag-a-strategy`). A release without claims can never enter. The claims are sealed: to change them, release a
new version.

## 2. Make a run that PROVES it
A green run is not proof when the result was already there before the run. Start from the other state:
- **Install / uninstall** (`install_app`, `uninstall_app`): Titan reads the phone's installed apps itself at the start
  and the end of the run. Install: the app must be ABSENT at the start. Uninstall: PRESENT at the start. Judged at once.
- **Everything else** (posting, a media handoff, VPN, settings): an administrator judges the run's screenshots by
  hand. Make the result visible on the last screens: the post on the account's own profile, the editor with the right
  media (put one decoy photo among the newest ones), the VPN app showing Protected and a location different from the
  one at the start.
- Use a private audience for posting tests (Only me). Public or destructive results need the owner's separate OK.

## 3. Check without submitting
`preview_authoring({path:{strategy_id, release_id}, body:{operation:"submit_library_entry", runId}})` →
`admissible` and `items` (code, severity, rule, pointer, nextAction). Fix every `error` item (for example
`release_has_no_claims`: release a new version with `outcomeClaims`; `primary_outcome_unclaimed`: tag a claimed outcome
first). A `warning` may stay — say it to the user if it limits who finds the strategy (`languages_unproven`).

## 4. Submit and read the verdict
`submit_library_entry({path:{strategy_id, release_id}, body:{runId}})`, then `list_library_entries({path:{strategy_id}})`:
- install/uninstall claims → approved or refused at once; a refusal note says what the run did not show.
- other claims → pending until an administrator judges them. That is normal; never resubmit to hurry it.
Tell the user one plain line: "It's in the recommended library now" / "It's waiting for review" / "It wasn't accepted:
<the note in plain words> — I'll fix that and test again."

## 5. Keep it true
After a fix, release the new version, prove it again and submit it; the old entry stays until you withdraw it.
A release in the library stops working (it fails for users, the app changed): fix it, or ask the user before
`withdraw_library_entry` — withdrawing removes it from everyone's recommended results.
