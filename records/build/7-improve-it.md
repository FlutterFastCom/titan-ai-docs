---
id: build/7-improve-it
kind: workflow
title: "Step 7 — make it better"
summary: "Read for: improve strategy, fix strategy, change a step, new version, iterate"
tools: ["get_definition", "save_definition", "create_release", "create_strategy_preset", "put_preset_inputs", "archive_strategy_preset", "answer_strategy_comment"]
links: ["goals/fix-a-failed-run", "goals/run-a-strategy", "goals/run-at-scale"]
---
# Step 7 — make it better

1. From step 6, name the one step that failed and why (the screen it was on, what it tried).
2. Change only that step's instructions or tools:
   `create_prompt_part_version` (and/or `create_tool_set_version`) → `create_prompt_part_preset_version` with the
   complete `{chatConfigAuthored, parts, toolSetVersionId}`.
3. `get_definition` → put the new composition version on that step → `save_definition` with the current
   `expectedVersionId` → `create_release` for the new version, then re-check its tags (`build/tag-a-strategy`). If it is a sub-strategy, release it and then update and
   re-release every parent that calls it (pins never move by themselves).
4. Run settings are pinned to the old release. Create new run settings from the new release (`create_strategy_preset`),
   then optionally archive the old ones. `put_preset_inputs` only changes inputs, never the release.
5. Test it on one phone (a posting step as a private test, Only me — `goals/run-a-strategy` step 5) and watch it to
   the end. It failed: back to step 1, no question. It passed: put the real run or batch on the new release
   (`goals/run-at-scale` step 7) and report after: "Fixed the upload step — it now waits for the editor. It worked on
   iPhone A."

Change one thing per round; at most 3 materially different fixes for one failure. Stop when the next step is the
user's (a CAPTCHA, money or plan, deleting their content), the same step failed the same way after your fix, or you have clear
evidence of a Titan fault (`goals/fix-a-failed-run` step 6).

When you change the steps of a strategy that has a plan, send the changed plan fields with `save_definition` as
`plan`; only the fields you send are checked (`reference/plan-schema`).

## Admin comments on the user's strategies
The load reply lists open comments a Titan admin left on the user's strategies (must-fix or suggestion). Tell the user
in one plain line what the comment asks. Then:
- they agree: fix it, release, then `answer_strategy_comment({path:{strategy_id, comment_id}, body:{answer:"accepted",
  fixedInReleaseId}})` with that new release;
- they disagree: `answer:"rejected"` with `reason` = the user's own reason in their words. Never invent a reason.
An unanswered comment changes nothing by itself; an admin may hide a strategy from other users' search.
