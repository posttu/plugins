---
type: llm
---

PASS if the response discovers real piece schemas (`list_pieces`/`get_piece`) and channels (`list_channels`), uses `rss_new_item` with `{{trigger.title}}`/`{{trigger.link}}` (or `summary`), wires an AI step (`ai_ask_ai`) to a social posting step via `{{steps.<stepId>.*}}`, validates the draft with `test_workflow` + `get_workflow_run_details`, and asks confirmation before calling `publish_workflow`.
FAIL if it skips schema discovery, omits draft testing, or publishes without confirmation.
