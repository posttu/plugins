# Get a recording ready

Simple MCP works with recordings in the connected workspace. Never substitute a URL, file path, chat attachment or external ID for `mediaId`. A project link from `https://posttu.com/dashboard/clipper?project=…` can identify a project. Verify it with `get_clipper_project` before using its fields.

- For a local file, use the workspace Media uploader. Use **Recording** in [Clipper](https://posttu.com/dashboard/clipper) for a direct public HTTPS file without redirects or an eligible single-video post published through this workspace. For other watch pages, upload the original file.
- For a public podcast feed, use **Podcast** and select the intended episode. Dashboard submissions can start processing. For an estimate alone, first add the file to Media without starting analysis.
- For an automated import alone, use a separately authorized [Full MCP or REST connection](https://docs.posttu.com/guides/clipper#choose-a-recording) with `clipper:import` and `clipper:write` in addition to `clipper:read`. Leave this plugin on Simple MCP. Once ready, use `list_clipper_sources` or find the existing project. Avoid a second start.

## Quote or start

Keep each key with its exact arguments for recovery. Substitute actual IDs and fresh keys in examples.

For a quote only, call `estimate_clipper` once and stop. This saves a private estimate for 30 minutes and spends no credits.

```json
{
  "action": "start",
  "mediaId": "media_interview",
  "options": { "mode": "both", "count": 2, "aspect": "9:16" },
  "requestApproval": false,
  "idempotencyKey": "show-17-quote"
}
```

Simple supports `action: "start"` only. For text alone set `options.mode` to `transcript`. For highlights choose `clips` or `both`, a `count` of 1–12 and an `aspect` of `9:16`, `16:9`, `1:1` or `4:5`. Explain the recording, settings, `speechCredits`, `analysisEstimate`, `maxCredits` and expiry. A cached transcript avoids a second transcription charge. Analysis can still cost credits. The workspace must cover the maximum hold to start. Unused credits return after processing.

When the user requests generation, set `requestApproval: true` with `clipper:generate` on the first estimate. If changing a quote, use a new key. Processing can include speech and sampled frames. Check any existing decision with `get_clipper_estimate` using `estimateId`.

| Status | Next step |
| --- | --- |
| `quoted` | Report the quote. Request approval only when the user wants to proceed. |
| `pending` | Give the user their private `reviewPath` on `https://posttu.com`. Recheck that estimate after review. |
| `approved` | Verify the recording, options, expiry and user’s budget. A saved allowance can approve the work. Call `start_clipper` with only the exact `estimateId`, `approvalId`, unchanged `maxCredits` and a new `idempotencyKey`. |
| `consumed` | Follow the returned `operationId`. |
| `declined` or `expired` | Stop on a decline. If the estimate expired and the work is still authorized, obtain a fresh estimate. |

## Track and recover

- Save `operationId`. Check `get_clipper_operation` on the same connection after `pollAfterSeconds` while present, with a deadline. Report pending work with its ID if you cannot keep checking. Report the charge from `billing.chargedCredits` only when `billing.status` is `settled`. Check the final status and `needsRecovery` before continuing.
- If a start, edit, caption switch, version save, render, draft batch or cancellation loses its receipt, use `find_clipper_operation` with the original tool name and key. For example, `{"action":"start_clipper","requestKey":"show-17-start"}`. If `resumeWithSameKey` is true, repeat the original command with identical arguments and key. Never launch another job to check progress.
- For a lost estimate or rule write, replay that exact call with its original key and recheck the current state. For a conflict, reconcile the receipt and refresh the affected project or rule. On throttling, respect `retryAfterSeconds`. Follow `recovery` and check [agent activity](https://posttu.com/dashboard/clipper?agents=activity) if the outcome remains uncertain.
- To cancel work started by this connection, confirm the specific active job and explain that completed work may still be charged. Use `cancel_clipper_job` with `clipper:write`, the latest `projectId`, `revision`, `jobVersion`, active `operationId`, `confirm: "CANCEL"` and its own key.
