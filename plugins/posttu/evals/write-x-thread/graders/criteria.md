---
type: llm
---

PASS if the response delivers a 4-part X thread where every single post is strictly <= 280 characters, opens with a concrete hook rather than a vague teaser, and provides valid Posttu JSON using `postDetails.base.text`, `postDetails.base.thread`, and `other.threadCounter`.
FAIL if any post exceeds 280 characters or the Posttu thread JSON structure is missing or malformed.
