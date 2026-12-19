---
id: rules/diagnosis-fix-issue-pointer
kind: rule
title: "Fix exactly the field each issue points to, then send once more"
summary: "Read for: invalid_request, error.issues, pointer, validation error, wrong field"
rule:
  groups: [diagnosis]
  level: refuse
  source: "tools/recovery.md:19, tools/run-requirements.md:12, tools/strategy-review.md:16, assistant/protocol-core.md:42, explain/errors.md:13, explain/codes-batch-drafts.md:17, explain/codes-batch-live.md:18"
---
## Do
- When a refusal carries issues, fix exactly the member each issues[].pointer names, in the returned order.
- Then send the request once more.
## Don't
- Repeat the request unchanged.
- Compare schemas generically, or aggregate or reorder the issues.
## Why
- The pointer names the exact field the server refused; anything broader changes fields that were fine.
