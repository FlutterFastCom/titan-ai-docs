---
id: rules/run-repeat-check-every-pass
kind: rule
title: "Check every pass of a repeated group before reporting"
summary: "Read for: repeat, random pause, all 10 posted, passes"
rule:
  groups: [run, posting]
  when: { tools: [save_preset_plan, list_user_run_passes], codes: [] }
  level: text
  source: "recipes/repeat-with-pauses.md:15, recipes/repeat-with-pauses.md:18, build/3-steps.md:41, build/6-check-the-result.md:20"
---
## Do
- Offer a random pause range between repeats.
- Check every pass of a repeated group with list_user_run_passes before reporting a count.
## Don't
- Report "all 10 posted" from the group being marked done.
## Why
- One successful pass marks the whole repeated group done, so the group status can hide failed passes.
