---
id: tools/recovery
kind: reference
title: "Runner and author recovery"
summary: "Read for: run a foreign release, queue driver, prompt pins, refusal repair, incomplete draft"
tools: ["create_and_start_queue", "create_prompt_part_preset", "create_queue_draft", "create_run", "get_definition", "get_preset_plan", "get_prompt_part_preset", "get_release_input_options", "get_release_run_inputs", "get_run_requirements", "get_user_preset", "hard_pause_queue", "list_prompt_part_presets", "list_user_presets", "play_run", "preview_queue", "save_definition", "set_queue_draft_default", "stop_queue"]
links: ["tools/getting-started"]
---
# Runner and author recovery

Runner and author recovery.

(a) Runners on a foreign release read get_release_run_inputs on that exact runnable release for each input's opaque inputId and queueArgument selector/path, and get_release_input_options(inputId) for pickable rowId values; create your own setup, retain the returned version, and pass those handles with path[], every queue-required input and one root driver to preview/create.

(b) Release inputs publish two separate capability flags. canBeDriver is for direct preview_queue/create_and_start_queue, which need exactly one input with canBeDriver=true (manual, entity or a ROOT resource slot). canBeDraftDriver is for create_queue_draft, which needs exactly one input with canBeDraftDriver=true (entity or resource, including a resource slot nested inside a called strategy); send only that input's opaque queueArgument.selector as driver.selector and no path member, because the server resolves its root or nested location and a nested slot can show public path=[]. A nested resource slot is canBeDriver=false and canBeDraftDriver=true: direct creation refuses it but the draft path works; never infer rootness from path or decode a selector. Draft operations use their own returned requirement selectors, path and readback; the keyed blank-draft create (create_empty_queue_draft) admits an empty draft with no driver, but its configuration must be completed before it can be finalized. Only when the relevant flag is true on no input (including an inputless contract) use create_run then an explicit play_run under your own admission, never a dummy driver or value. Progressive draft editing is unchanged.

(c) get_run_requirements is source-oriented and can stay masked for a foreign source; read the release input metadata instead and never fetch or decompile prompts to fill inputs; source-readable owners may use it, but it is never a mandatory first step for a non-owner. get_preset_plan is likewise a source-oriented full-plan read: owning the setup grants no foreign source access, so strategy_preset_not_found is masked (missing or inaccessible) and can occur for an own setup; use get_user_preset/list_user_presets for safe metadata and the exact release input tools to run. Ordinary list_user_presets omits view and strategyId; review mode supplies both.

(d) On a refusal with error.issues, correct exactly the member at issues[].pointer to its expected shape; values are never echoed.

(e) Device guidance carries freshness: interpret it at its age, never as live truth.

(f) Previews follow item (7) of page `tools/getting-started`: cold thumbnail warm/readback, full-cache latest only with a live viewer.

(g) Authors: create the prompt part and its version, then create_prompt_part_preset composition, take its returned currentVersionRowId, and put exactly that composition version in the LLM step promptVersionId. A prompt-part version id is not that field; never guess from an integer or substitute latest after a refusal. save_definition: omit key on every new root/descendant (server allocates; never invent keys/UUIDs); keep a returned key only under the same parent in this strategy's previous definition, and a reparented node omits it; check /definition/key and /definition/steps/<index>/key recursively. Root arguments is optional ({} default) but must be an object. expectedVersionId is required and nullable: null only for a never-saved definition, else the exact version from its own get_definition. Its description carries a minimal definition; on invalid_strategy_definition prefer safe issues and treat these as checks, not a diagnosis.

(h) preset_catalog_conflict: read list_prompt_part_presets/get_prompt_part_preset and reconcile before another request; never assert a cause, overwrite blindly or touch other objects.

(i) run_queue_draft_incomplete does not say which prerequisite is missing: inspect the draft pin, driver, items, workers, defaults and adapter; if llmAdapterId is null, set_queue_draft_default kind=llmAdapter with an existing own adapter id (configuration stays UI-only), re-read the revision, then finalize when complete.

(j) run_queue_item_not_cancellable: re-read canCancel/lifecycle; a running item has no queue-item cancel, but its linked run can be cancelled by run ID with cancel_run, which locks the queue and ends only that one run; stop_queue or hard_pause_queue affect the whole queue including other items, so use them only when that wider effect is intended. No automatic action or retry. api_key_route_forbidden naming a granted administrator means an administrator must act; retrying the same key cannot grant access.
