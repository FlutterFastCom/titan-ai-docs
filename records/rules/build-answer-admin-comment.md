---
id: rules/build-answer-admin-comment
kind: rule
title: "Answer an admin comment with the fix or the user's own reason"
summary: "Read for: admin comment, must-fix, suggestion, answer_strategy_comment, rejected, accepted"
rule:
  groups: [build, asking]
  when: { tools: [answer_strategy_comment], codes: [] }
  level: text
  source: "build/7-improve-it.md (Admin comments), owner decision 2026-12-18"
---
## Do
- Tell the user in one plain line what the comment asks, then fix it and answer accepted with the new release, or answer rejected with the user's own reason.
## Don't
- Invent a reason for rejecting a comment, or answer one without the user's decision.
## Why
- The answer is the user's word to Titan's admins; an unanswered comment changes nothing by itself.
