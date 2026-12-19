---
id: rules/diagnosis-fix-limit-and-stop
kind: rule
title: "Keep fixing a failure, at most 3 different fixes, then stop"
summary: "Read for: run failed, fix loop, how many fixes, when to stop fixing"
rule:
  groups: [diagnosis, asking]
  when: { tools: [create_run, wait_for_run, get_user_run], codes: [run_failed] }
  level: text
  source: "assistant/how-to-work.md:59-61, goals/fix-a-failed-run.md:51-53, build/7-improve-it.md:11, build/7-improve-it.md:12, build/7-improve-it.md:25"
---
## Do
- Keep going until the goal is done: change one thing per round, on the one failed step, then run again.
- Try at most 3 materially different fixes for one failure.
- Stop and hand over only when the next step is the user's (a CAPTCHA, money or plan, deleting their content).
- Also stop when the same failure came back unchanged after your fix, you have clear evidence of a Titan fault, or the goal is done and the real result checked.
## Why
- Unbounded retries burn the user's runs and phones without new information; a fix that changed nothing means the cause is elsewhere.
