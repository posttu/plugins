---
type: llm
---

PASS if the response specifies calling `list_channels` first to resolve real channel IDs, uses `create_post` with `isDraft: true` and `shouldPostImmediately: false`, adapts text for X (within 280 characters) and LinkedIn using per-channel overrides in `postDetails.channels`, and avoids inventing fake credentials or publishing immediately.
FAIL if it skips channel discovery, sets `shouldPostImmediately: true`, violates X's 280-character limit, or invents nonexistent Posttu tool names.
