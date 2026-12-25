---
type: llm
---

PASS if the response specifies calling `list_channels` first to resolve real channel IDs, uses `create_post` with `isDraft: true` and `shouldPostImmediately: false`, writes a Facebook post and a distinct Instagram caption using per-channel overrides in `postDetails.channels`, and avoids inventing fake credentials or publishing immediately.
FAIL if it skips channel discovery, sets `shouldPostImmediately: true`, schedules a post, assumes a channel when multiple accounts match, or invents nonexistent Posttu tool names.
