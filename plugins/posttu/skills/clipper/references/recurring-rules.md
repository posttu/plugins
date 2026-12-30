# Propose or pause a Clipper rule

Use `clipper:rules` with `clipper:read`. Once activated in Posttu, a rule can create private projects from future original videos published through Posttu. The rule never publishes the resulting clips.

## Preview

1. Use `list_clipper_rules` for this connection’s proposals and eligible channels. Page through rules with `cursor` from `nextCursor` and channels with `channelCursor` from `nextChannelCursor`. Check existing rules before proposing another.
2. Resolve the channels, duration threshold, clip settings and both spending limits. `perRunCredits` covers all original videos in one publication including cross-posts. `monthlyCredits` covers the workspace calendar month and must be at least the per-publication limit. Use the user’s limits.
3. Call `preview_clipper_rule` with up to 12 samples. This spends no credits. For example, with these illustrative limits, “over ten minutes” excludes a 600-second video. Use `at_least` to include it.

```json
{
  "rule": {
    "name": "Weekly interviews",
    "channelIds": ["ch_studio"],
    "thresholdSeconds": 600,
    "comparison": "over",
    "perRunCredits": 350,
    "monthlyCredits": 1050,
    "options": {"mode": "both", "count": 2, "aspect": "9:16"}
  },
  "samples": [{"durationSeconds": 600}, {"durationSeconds": 720}]
}
```

Report sample decisions, `transcriptionCredits` and `exceedsPublicationLimit`. The limit check compares transcription alone with the per-publication cap. If `analysisExtra` is true, explain that the full credit hold also covers analysis. An eligible sample with `exceedsPublicationLimit: false` can still exceed the available budget. Never raise a user’s caps automatically. Enter `null` for unknown duration and `isDerivative: true` for a Clipper export. Exports are excluded. Stop here for a preview request.

## Save or pause

- To save a reviewed proposal, call `save_clipper_rule` with the exact `rule`, returned `fingerprint`, `confirm: "SAVE_PAUSED"` and a new key. Omit samples. Report the returned `paused` state and link to `reviewPath` on `https://posttu.com` for a workspace member to activate it. Never substitute a general automation.
- To pause an active rule from this connection, confirm the exact rule and explain that work already performed may incur charges. Use `pause_clipper_rule` with its `ruleId`, latest `version`, `confirm: "PAUSE"` and a new key. If already paused, report that. For a lost response, replay only the identical call and key, then check the current rule.
