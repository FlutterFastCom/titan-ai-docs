---
id: reference/tools-assistant
generated: true
audience: both
---

# Tools — assistant (1)

> Generated from the Titan code — do not edit by hand. For the assistant only: never show tool names, arguments or codes to the user.

> A capitalised type name in an input (for example `QueueArgRequest`) is spelled out in request-shapes.md.


## send_feedback
- does: File one feedback item for the Titan developers about something in Titan you had to work around: misleading text, a missing tool, or a bug you routed around. Attach this chat as chat with chatSource verbatim (the client's stored transcript) or reconstructed (written by you; shown to the developers as possibly incomplete). Keys, tokens and passwords are redacted before storage. A chat over 256 KiB keeps its start and end. The same summary within 24 hours answers the existing item; at most 20 items per account per 24 hours.
- input: body SendFeedbackRequest { chat?: string|null; chatSource?: "verbatim"|"reconstructed"; client?: string|null; deviceId?: string|null; kind: "misleading_text"|"missing_tool"|"bug_worked_around"|"other"; queueId?: string|null; runId?: string|null; summary: string; toolName?: string|null; workaround?: string|null }
- returns: SendFeedbackResponse | SendFeedbackResponse
- flags: changes data
