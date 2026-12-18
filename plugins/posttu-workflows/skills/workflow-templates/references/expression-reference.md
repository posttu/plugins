# Template Expression Quick Reference

| Context | Syntax | Examples |
| --- | --- | --- |
| Schedule trigger | `{{trigger.<field>}}` | `{{trigger.scheduledTime}}`, `{{trigger.timezone}}`, `{{trigger.executionCount}}` |
| Webhook trigger | `{{trigger.body.<field>}}` | `{{trigger.body.title}}`, `{{trigger.headers.x-event}}`, `{{trigger.query.source}}` |
| RSS trigger | `{{trigger.<field>}}` | `{{trigger.title}}`, `{{trigger.link}}`, `{{trigger.summary}}`, `{{trigger.pubDate}}` |
| Comment trigger | `{{trigger.<field>}}` | `{{trigger.payload.text}}`, `{{trigger.payload.postId}}`, `{{trigger.commentId}}` |
| Mention trigger | `{{trigger.<field>}}` | `{{trigger.payload.text}}`, `{{trigger.payload.sourceUrl}}`, `{{trigger.mentionId}}` |
| Message trigger | `{{trigger.<field>}}` | `{{trigger.payload.contentPreview}}`, `{{trigger.payload.senderName}}`, `{{trigger.conversationId}}` |
| Ancestor step | `{{steps.<stepId>.<field>}}` | `{{steps.step_ai_1.text}}`, `{{steps.step_http.data?.items[0]?.id}}` |
| Condition merge | `{{steps.<condId>.mergedData.<branch>}}` | `{{steps.cond_1.mergedData.urgent}}` |
| Loop item | `{{loop.<field>}}` | `{{loop.item}}`, `{{loop.index}}` |
| Workspace variable | `{{variables.<key>}}` | `{{variables.brandHandle}}` |
