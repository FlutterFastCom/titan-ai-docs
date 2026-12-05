---
id: tools/run-requirements
audience: both
intents: [run requirements, run inputs, resource input, run settings]
tools: [create_and_start_queue, preview_queue]
---
# Run requirements and run inputs

Run requirements has four mutually exclusive selectors: presetVersionId is a prompt preset version, strategyId is visible strategy authoring metadata, strategyPresetId selects your current saved strategy preset, and strategyPresetVersionId selects your exact saved strategy preset version. Root pickers/scalars use the root scope; calls[].path and its pickers/scalars identify each nested scope. Copy selector keys and paths exactly. Echo returned strategyPresetVersionId into preview_queue/create_and_start_queue to keep the same immutable plan; omitted pins select the current saved preset at request time. Template/plan reads are owner-scoped read rights. Running is not authoring: setup create, metadata, plan Save, inputs, archive/restore and release-ID Start use existing granted runner admission with no author capability, keep caller ownership, source rights, exact pins and resource checks, and Save keeps whole-plan validation and expectedVersionId CAS.

A run resource input selects one of your own rows through its neutral inputId: the declared original type UUID, the exact schemaVersion the strategy pins and your own row UUID; never also supply an argument that resource fills. Create, Play and requeue recheck the live own row, exact schema and prepared revision; a refusal returns one of invalid_resource_binding, run_inputs_missing, resource_row_not_found, resource_schema_version_mismatch or resource_row_revision_conflict with error.issues naming the public field, or request scope for stored selections. Fix that member rather than comparing schemas generically. Selected files are checked at Save and at a fresh Start, and queued execution also checks frozen selections: the worker verifies that they still match and gets fresh evidence from the owning agent before committing the run. In a direct run request an unavailable file returns run_execution_unavailable; the queue worker records the separate reason resource_files_unavailable for a queued run.
