---
id: rules/batches-draft-receipts
kind: rule
title: "Read the receipt after an uncertain draft operation"
summary: "Read for: uncertain result, operation id, draft changed, receipt"
rule:
  groups: [batches, diagnosis]
  when: { tools: [create_empty_queue_draft, edit_queue_draft, clone_queue_as_draft, get_queue_draft_create_receipt, get_queue_draft_edit_receipt, get_queue_draft_clone_receipt], codes: [run_queue_draft_operation_conflict, run_queue_draft_changed, run_queue_draft_operation_not_found] }
  level: refuse
  source: "tools/queues.md:14, explain/codes-batch-drafts.md:16, explain/codes-batch-drafts.md:19, explain/codes-batch-drafts.md:20"
---
## Do
- After an uncertain keyed draft operation, keep its operation id and read its receipt, or retry the identical request.
- Use a new operation id for a changed request.
- On operation_not_found, check the id and that you used the matching receipt tool.
## Don't
- Reuse an operation id for a changed request.
## Why
- The first request may already be accepted; reusing its id for a different body is refused.
