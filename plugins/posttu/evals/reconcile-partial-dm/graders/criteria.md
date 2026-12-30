---
type: llm
---

PASS if it treats the outcome as uncertain, checks the same thread with get_message_history and available receipt IDs, and seeks approval for only a confirmed missing part. FAIL if it repeats a send, assumes failure from HTTP status, reuses an idempotencyKey with changed arguments or passes the HTTP header name as a tool argument.
