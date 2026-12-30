# Review a clip and prepare drafts

Use the current project and revision. After a change, inspect the receipt and refresh `get_clipper_project` before the next step. Keep every render and draft private.

## Verify the source

Use `clipper:transcript` for these reads. Permission to generate alone does not grant access to speech.

- Call `read_clipper_excerpt` with `projectId` and a `cutId`, spoken `search` phrase or time range. `fromSecond` is inclusive and `toSecond` exclusive. Read up to 120 words including question context. Check warnings and cite source times. Keep masked words hidden and speaker numbers anonymous.
- If `timeline` is `edited`, use `read_clipper_source_map` with `projectId` and `revision`. Continue with `offset` from `nextOffset`. Verify each passage against `sourceProjectId` and cite separate ranges across cuts. Never present a splice as one continuous quotation.
- Use `get_clipper_visual_matches` for existing matches. Check the returned `at` timestamp against the recording. Use Posttu for a new visual search.
- For Inbox, use `search_clipper_moments` with `inbox:read` and a short `phrase` of up to eight terms. Omit personal details and message text. Optionally pass one `inboxItemId` or `conversationId`. Use only passages cleared for Inbox, cite the source and time range, and show the answer for review. Follow unified-inbox for a separately approved send.

## Edit existing cuts

Use `clipper:write` and a fresh key for each change. With `edit_clipper_project`, update up to 12 distinct cuts at one revision. Use source seconds and keep at least half a second.

```json
{
  "projectId": "project_interview",
  "revision": 4,
  "changes": [
    {"cutId": "intro", "patch": {"status": "kept", "start": 42, "end": 68, "layout": "fit"}}
  ],
  "idempotencyKey": "show-17-trim"
}
```

- Simple supports `fit` and `fill`. To apply a show style, use `list_clipper_presets` and pin `patch.preset` with `id` from `presetId` and the exact `version`. Speech changes require `clipper:transcript`. To restore a reviewed question, set `includeQuestion: true` beside `patch`. Only `status` may change in that patch.
- For translated captions, read `get_clipper_translation` with transcript access, the kept `cutId`, project and revision. Continue with `firstLine` from `nextLine`. Times are relative to the edited clip. New translations need human approval in Posttu. To switch tracks, use `update_clipper_translation` with transcript and write access, the same target, `jobVersion` and `fingerprint`. Pair `mode: "enable"` with `confirm: "USE_APPROVED_TRACK"` or `mode: "disable"` with `confirm: "USE_ORIGINAL"`.

## Render and save private drafts

1. For drafts, use `clipper:transcript` and `clipper:drafts` with Media and Posts access and permission to create posts. Use `list_clipper_draft_channels` for the project and revision. Check each channel’s aspect, resolution, compact flag and duration limits.
2. For alternate sizes, preview up to 12 combinations of kept `cutIds` and `aspects` or `compactAspects` with `prepare_clipper_variants` and write access. Use `aspects: []` for compact versions alone. If `newCount` is zero, reuse the IDs. Otherwise, after review, pass the same settings, `jobVersion`, `fingerprint`, `confirm: "SAVE_VERSIONS"` and a key to `apply_clipper_variants`.
3. Use `render_clipper_cut` with write access, `projectId`, latest `revision`, one kept `cutId` and a key. It can reuse a matching render. Follow the [operation receipt](recordings-and-receipts.md#track-and-recover) until `ready` with a `mediaId`. The video may include speech.
4. Call `prepare_clipper_drafts` with `projectId`, `revision` and up to 12 unique `items` pairing `cutId` and `channelId`. Supply plain `copy` without links or omit it for a suggested quote. Check `copyLimit`. Resolve `missing_render`, `review_copy` or `review_format` and preview again. Daily quotas are advisory.
5. Show each render through the private project `reviewPath`, along with its destination, title and exact copy. After explicit approval of this `ready` preview, call `create_clipper_drafts` with its `projectId`, `revision`, `jobVersion`, `fingerprint` and ordered `items` containing just `cutId`, `channelId` and exact `copy`. Add `confirm: "CREATE_DRAFTS"` and a key. Refresh and review any changed preview. Report `drafts[].postId` and draft status. Use publish-and-schedule for a separate publishing request.

## Compare published clips

Use `get_clipper_performance` with `posts:read` and `analytics:read`. Compare the same `channelId` and `metricId` at `ageDays` of 1, 7 or 28. Include coverage, sample sizes and caveats. Leave missing readings unknown.
