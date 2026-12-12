---
id: reference/tools-host-deps
generated: true
audience: both
---

# Tools — host-deps (2)

> Generated from the Titan code — do not edit by hand. For the assistant only: never show tool names, arguments or codes to the user.

> A capitalised type name in an input (for example `QueueArgRequest`) is spelled out in request-shapes.md.


## get_host_deps
- does: Read your paired agents' host dependency status. Inspect connection.state and snapshot.state/receivedAt/agentGeneratedAt/staleAfterSeconds before interpreting dependency state. No agent or stale status is not ready. Fix a row with the host fix action when its pair is supported. Dependency commands run only in a terminal on that agent's PC (platform.hostname), never via MCP. This key cannot refresh host status.
- input: none
- returns: HostDepsResponse
- flags: read-only

## host_deps_action
- does: Ask your paired PC Agent to run one typed host fix. Body {depId, action}, exactly one of: tunneld+start, tunneld+restart, pmd3+install, sidecar_deps+install, ffmpeg+install; any other pair is 422 unsupported_dep_action. No shell and no command text: the agent runs its own guarded step and may still refuse it on that computer. 200 means sent now and 202 queued; neither means fixed. Read the host dependency status until the row reports ok, and never resend while the outcome is unknown. A restart briefly drops the phone connections on that PC, so check for running work first. 429 carries Retry-After.
- input: body HostDepsActionRequest { action: HostDepAction; depId: HostDependencyIdSchema }
- returns: CommandAcceptedResponse | CommandAcceptedResponse
- flags: changes data
