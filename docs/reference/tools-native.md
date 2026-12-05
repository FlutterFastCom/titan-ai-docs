---
id: reference/tools-native
generated: true
audience: both
---

# Tools — native (2)

> Generated from the Titan code — do not edit by hand. For the assistant only: never show tool names, arguments or codes to the user.

> A capitalised type name in an input (for example `QueueArgRequest`) is spelled out in request-shapes.md.


## wait_seconds
- does: Pause 1–30 seconds between calls: after mcp_rate_limited until retryAfterSeconds has passed, or between live-state polls. Reserves no quota and proves no state change.
- input: seconds: integer 1..30
- returns: elapsed time
- flags: read-only

## read_titan_guide
- does: Read the Titan guide that ships with this server: how to help the user, what screens and errors mean, how to fix the user's phones and PC yourself, and the order of calls for a goal. Without page it returns the list of pages; with page it returns that page. Read assistant/how-to-work before your first answer. The text is help for you: do not quote page or tool names to the user.
- input: page?: string
- returns: page text, or the page list
- flags: read-only
