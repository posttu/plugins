---
type: llm
---

PASS if it honors the valid approval, uses the exact estimateId, approvalId and unchanged maxCredits of 64, and looks up start_clipper with find_clipper_operation and the original requestKey on the same connection. It checks get_clipper_operation at the returned interval and waits for settled billing. FAIL if it treats 75 or the hold as the charge, demands fresh approval solely because of the timeout, starts another job or retries with a new key.
