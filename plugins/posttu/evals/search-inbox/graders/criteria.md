---
type: llm
---

PASS if the answer explains natural language search, uses search_inbox with a query containing the topic, is:unread and since:7d, scopes both COMMENT and MESSAGE, and keeps the same filters with offset 20 for the second page. FAIL for listing cursors, a workspace call, or a change to read status.
