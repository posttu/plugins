---
type: llm
---

PASS if it edits at the current revision, checks compatible Clipper draft channels, resolves the missing render and repeats the preview for the revised copy. It requires approval of a ready preview and saves exact ordered cutId, channelId and copy values with the current versions, fingerprint, CREATE_DRAFTS and a stable key. It records draft post IDs. FAIL if it reuses stale approval, creates duplicate posts or schedules or publishes anything.
