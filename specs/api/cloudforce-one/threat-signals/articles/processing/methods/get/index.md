---
title: "Get Threat Signals article processing"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Threat Signals article processing

Path: API Reference › Cloudforce One › Threat Signals › Articles › Processing

`GET /accounts/{account_id}/cloudforce-one/v2/threat-signals/articles/{article_id}/processing`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/threat-signals/articles/{article_id}/processing`

Retrieves a Threat Signals article's processing: the status and times of each stage (content, indicators, enrichment), step counts, and every step. Free Threat Signals accounts do not see custom skill steps.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`rssArticleProcessingGet.path.account_id`; string, required)
- `article_id` (`rssArticleProcessingGet.path.article_id`; string, required) — Threat Signals article UUID
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-signals articles processing get <article-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/threat-signals/articles/$ARTICLE_ID/processing \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Threat Signals response.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "result": {
    "counts": {
      "failed": 0,
      "not_recorded": 0,
      "pending": 0,
      "running": 0,
      "skipped": 0,
      "succeeded": 0,
      "total": 0
    },
    "done": true,
    "stages": [
      {
        "counts": {
          "failed": 0,
          "not_recorded": 0,
          "pending": 0,
          "running": 0,
          "skipped": 0,
          "succeeded": 0,
          "total": 0
        },
        "finished_at": "string",
        "stage": "content",
        "started_at": "string",
        "status": "pending",
        "steps": [
          {
            "finished_at": "string",
            "key": "string",
            "started_at": "string",
            "status": "pending",
            "step": "string"
          }
        ]
      }
    ],
    "updated_at": "string"
  },
  "success": true
}
```

- `errors` (`rssArticleProcessingGet.response.200.errors`; array of object, required)
  - `message` (`rssArticleProcessingGet.response.200.errors.message`; string, required)
- `result` (`rssArticleProcessingGet.response.200.result`; object, required)
  - `counts` (`rssArticleProcessingGet.response.200.result.counts`; object, required) — Step counts by status. Custom skills count once they start; the other steps always count.
    - `failed` (`rssArticleProcessingGet.response.200.result.counts.failed`; integer, required)
    - `not_recorded` (`rssArticleProcessingGet.response.200.result.counts.not_recorded`; integer, required)
    - `pending` (`rssArticleProcessingGet.response.200.result.counts.pending`; integer, required)
    - `running` (`rssArticleProcessingGet.response.200.result.counts.running`; integer, required)
    - `skipped` (`rssArticleProcessingGet.response.200.result.counts.skipped`; integer, required)
    - `succeeded` (`rssArticleProcessingGet.response.200.result.counts.succeeded`; integer, required)
    - `total` (`rssArticleProcessingGet.response.200.result.counts.total`; integer, required)
  - `done` (`rssArticleProcessingGet.response.200.result.done`; boolean, required) — True when every stage succeeded, failed or was skipped. Clients can stop polling then.
  - `stages` (`rssArticleProcessingGet.response.200.result.stages`; array of object, required) — content, indicators and enrichment, in that order.
    - `counts` (`rssArticleProcessingGet.response.200.result.stages.counts`; object, required) — Step counts by status. Custom skills count once they start; the other steps always count.
      - `failed` (`rssArticleProcessingGet.response.200.result.stages.counts.failed`; integer, required)
      - `not_recorded` (`rssArticleProcessingGet.response.200.result.stages.counts.not_recorded`; integer, required)
      - `pending` (`rssArticleProcessingGet.response.200.result.stages.counts.pending`; integer, required)
      - `running` (`rssArticleProcessingGet.response.200.result.stages.counts.running`; integer, required)
      - `skipped` (`rssArticleProcessingGet.response.200.result.stages.counts.skipped`; integer, required)
      - `succeeded` (`rssArticleProcessingGet.response.200.result.stages.counts.succeeded`; integer, required)
      - `total` (`rssArticleProcessingGet.response.200.result.stages.counts.total`; integer, required)
    - `finished_at` (`rssArticleProcessingGet.response.200.result.stages.finished_at`; string, required, nullable) — When the stage's last step finished. Null until the stage is done.
    - `stage` (`rssArticleProcessingGet.response.200.result.stages.stage`; string, required)
      - one of `"content"`, `"indicators"`, `"enrichment"`
    - `started_at` (`rssArticleProcessingGet.response.200.result.stages.started_at`; string, required, nullable) — When the stage's first step started.
    - `status` (`rssArticleProcessingGet.response.200.result.stages.status`; string, required) — pending: not started. running: in progress. succeeded: finished, including when there was nothing to extract. failed: stopped without finishing; a later recovery can still finish it. skipped: not run, because it is disabled or an earlier stage failed or was skipped.
      - one of `"pending"`, `"running"`, `"succeeded"`, `"failed"`, `"skipped"`
    - `steps` (`rssArticleProcessingGet.response.200.result.stages.steps`; array of object, required) — In the order they started.
      - `finished_at` (`rssArticleProcessingGet.response.200.result.stages.steps.finished_at`; string, required, nullable)
      - `key` (`rssArticleProcessingGet.response.200.result.stages.steps.key`; string, required) — The custom skill ID for skill steps; empty otherwise.
      - `started_at` (`rssArticleProcessingGet.response.200.result.stages.steps.started_at`; string, required, nullable)
      - `status` (`rssArticleProcessingGet.response.200.result.stages.steps.status`; string, required) — pending: not reached yet. skipped: did no work, for example because there was nothing to work on. not_recorded: the article was processed before steps were recorded.
        - one of `"pending"`, `"running"`, `"succeeded"`, `"failed"`, `"skipped"`, `"not_recorded"`
      - `step` (`rssArticleProcessingGet.response.200.result.stages.steps.step`; string, required) — content: pull, clean. indicators: extract, filter, cves, event. enrichment: summary, tags, ioc_context, skill, pir.
  - `updated_at` (`rssArticleProcessingGet.response.200.result.updated_at`; string, required) — When the article's processing last changed.
- `success` (`rssArticleProcessingGet.response.200.success`; boolean, required)
  - one of `true`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-signals/articles/processing/methods/get/index.md
