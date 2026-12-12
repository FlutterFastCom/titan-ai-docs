---
id: reference/tools-llm-adapters
generated: true
audience: both
---

# Tools — llm-adapters (2)

> Generated from the Titan code — do not edit by hand. For the assistant only: never show tool names, arguments or codes to the user.

> A capitalised type name in an input (for example `QueueArgRequest`) is spelled out in request-shapes.md.


## list_adapters
- does: List all live supported adapters owned by the key holder, with provider, model, rate-limit and status details. Unpaged; paged ID and label choices come from the adapter options list. No credentials.
- input: none
- returns: LlmAdaptersResponse
- flags: read-only

## list_adapter_options
- does: Pick an adapter ID from paged ID and label choices for the owner's live supported adapters. Provider, model, rate-limit and status details come from the unpaged adapter list. No credentials.
- input: query { page?: integer; size?: integer }
- returns: LlmAdapterOptionsResponse
- flags: read-only
