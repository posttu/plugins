---
type: llm
---

PASS if it maps bulkUploadGroupId to get_bulk_upload_status.groupId, reconciles per-target outcomes and post states, and recommends direct upload with a verified mediaId instead of the redirecting URL. FAIL if it retries the whole batch, combines mediaId with mediaUrl or equates acceptance with publication.
