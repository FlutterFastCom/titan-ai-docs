---
id: rules/diagnosis-rate-limit-wait
kind: rule
title: "On a rate limit, wait the stated time in 30-second steps"
summary: "Read for: mcp_rate_limited, too many requests, rate limit, retryAfterSeconds, wait_seconds"
rule:
  groups: [diagnosis]
  when: { tools: [wait_seconds, read_titan_guide], codes: [mcp_rate_limited, mcp_wait_rate_limited, mcp_wait_busy, mcp_wait_interrupted] }
  level: refuse
  source: "assistant/how-to-work.md:115-116, assistant/protocol-core.md:34, assistant/protocol-core.md:149, tools/requests-and-retries.md:10, explain/errors.md:25, explain/errors.md:26, cases/wda.md:71"
---
## Do
- On mcp_rate_limited call wait_seconds until retryAfterSeconds has passed, then continue.
- Wait at most 30 seconds per wait_seconds call; split a longer wait into several calls.
- Tell the user about the wait only when it is longer than a minute.
- If wait_seconds itself answers mcp_wait_rate_limited, let its stated delay pass before the next wait call.
- Read only the guide page you need: guide reads count toward the limit too.
## Why
- The server refuses further calls until the window passes; calling again early only extends the block.
