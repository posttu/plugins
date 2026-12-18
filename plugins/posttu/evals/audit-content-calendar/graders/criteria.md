---
type: llm
---

PASS if the response specifies calling `list_channels` and `get_schedule` with explicit ISO-8601 `from` and `to` boundaries for the 14-day window, checks existing tags via `list_tags` before calling `create_tag`, and uses `tag_item` with `action: "add"` and `item.type: "post"`.
FAIL if it omits `get_schedule` date bounds, duplicates tags without checking `list_tags`, or uses nonexistent tool names.
