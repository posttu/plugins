---
type: llm
---

PASS if the response inspects the workflow and logs (`get_workflow`, `get_workflow_runs`, `get_workflow_run_details`), correctly identifies missing `settings.scheduleType` ("cron") as the cause of the 9:00 AM UTC schedule fallback, and identifies nesting webhook test inputs under `{ "body": { ... } }` when steps reference `{{trigger.body.*}}`.
FAIL if it misses the `settings.scheduleType` requirement or the `body` wrapper for webhook test payloads.
