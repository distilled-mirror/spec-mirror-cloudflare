---
title: "Get Threat Signals article"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Threat Signals article

Path: API Reference › Cloudforce One › Threat Signals › Articles

`GET /accounts/{account_id}/cloudforce-one/v2/threat-signals/articles/{article_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/threat-signals/articles/{article_id}`

Retrieves a Threat Signals article with its summary, tags, indicator status, processing status and relevance to the account's Priority Intelligence Requirements.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`rssArticleGet.path.account_id`; string, required)
- `article_id` (`rssArticleGet.path.article_id`; string, required) — Threat Signals article UUID
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-signals articles get <article-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/threat-signals/articles/$ARTICLE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const article = await client.cloudforceOne.threatSignals.articles.get(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: 'account_id' },
);

console.log(article.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
article = client.cloudforce_one.threat_signals.articles.get(
    article_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
)
print(article.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/cloudforce_one"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  article, err := client.CloudforceOne.ThreatSignals.Articles.Get(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    cloudforce_one.ThreatSignalArticleGetParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", article.ID)
}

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
    "bullet_points": {
      "impact": "string",
      "what_happened": "string",
      "who_affected": "string"
    },
    "content_r2_key": "string",
    "feed_display_name": "string",
    "feed_id": "9369c69c-ec8e-4e41-ac71-b17373635837",
    "fetched_at": "string",
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "indicator_extraction_status": "in_progress",
    "link": "string",
    "metadata": {},
    "processing": {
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
      "stages": {
        "content": {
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
          "started_at": "string",
          "status": "pending"
        },
        "enrichment": {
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
          "started_at": "string",
          "status": "pending"
        },
        "indicators": {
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
          "started_at": "string",
          "status": "pending"
        }
      },
      "updated_at": "string"
    },
    "published_at": "string",
    "read": true,
    "read_at": "string",
    "relevance": {
      "band": "low",
      "pir_id": "5f702593-61e9-4501-b0f6-56753e986b3d",
      "pirs": [
        {
          "band": "low",
          "pir_id": "5f702593-61e9-4501-b0f6-56753e986b3d",
          "requirement_basis": "current"
        }
      ]
    },
    "relevance_coverage": "current",
    "severity": "informational",
    "skill_version": "string",
    "source_count": 0,
    "summary": "string",
    "summary_r2_key": "string",
    "tag_skill_version": "string",
    "tags": [
      {
        "applied_by": "ai",
        "categoryId": "337f5e5d-288b-40d5-be14-901cc3acacc0",
        "uuid": "095be615-a8ad-4c33-8e9c-c7612fbf6c9f",
        "value": "string"
      }
    ],
    "title": "string"
  },
  "success": true
}
```

- `errors` (`rssArticleGet.response.200.errors`; array of object, required)
  - `message` (`rssArticleGet.response.200.errors.message`; string, required)
- `result` (`rssArticleGet.response.200.result`; object, required)
  - `bullet_points` (`rssArticleGet.response.200.result.bullet_points`; object, required, nullable)
    - `impact` (`rssArticleGet.response.200.result.bullet_points.impact`; string, required)
    - `what_happened` (`rssArticleGet.response.200.result.bullet_points.what_happened`; string, required)
    - `who_affected` (`rssArticleGet.response.200.result.bullet_points.who_affected`; string, required)
  - `content_r2_key` (`rssArticleGet.response.200.result.content_r2_key`; string, required, nullable)
  - `feed_display_name` (`rssArticleGet.response.200.result.feed_display_name`; string, required, nullable)
  - `feed_id` (`rssArticleGet.response.200.result.feed_id`; string, required)
    - format: `uuid`
  - `fetched_at` (`rssArticleGet.response.200.result.fetched_at`; string, required)
  - `id` (`rssArticleGet.response.200.result.id`; string, required)
    - format: `uuid`
  - `indicator_extraction_status` (`rssArticleGet.response.200.result.indicator_extraction_status`; string, required) — Progress of the article's indicator extraction and IOC contextualization run. complete and failed are terminal; unknown means no run has been recorded.
    - one of `"in_progress"`, `"complete"`, `"failed"`, `"unknown"`
  - `link` (`rssArticleGet.response.200.result.link`; string, required, nullable)
  - `metadata` (`rssArticleGet.response.200.result.metadata`; object, required, nullable)
  - `processing` (`rssArticleGet.response.200.result.processing`; object, required, nullable) — Processing status of each stage, with times and step counts. Every step is at /articles/{article_id}/processing. Null when it could not be read.
    - `counts` (`rssArticleGet.response.200.result.processing.counts`; object, required) — Step counts by status. Custom skills count once they start; the other steps always count.
      - `failed` (`rssArticleGet.response.200.result.processing.counts.failed`; integer, required)
      - `not_recorded` (`rssArticleGet.response.200.result.processing.counts.not_recorded`; integer, required)
      - `pending` (`rssArticleGet.response.200.result.processing.counts.pending`; integer, required)
      - `running` (`rssArticleGet.response.200.result.processing.counts.running`; integer, required)
      - `skipped` (`rssArticleGet.response.200.result.processing.counts.skipped`; integer, required)
      - `succeeded` (`rssArticleGet.response.200.result.processing.counts.succeeded`; integer, required)
      - `total` (`rssArticleGet.response.200.result.processing.counts.total`; integer, required)
    - `done` (`rssArticleGet.response.200.result.processing.done`; boolean, required) — True when every stage succeeded, failed or was skipped. Clients can stop polling then.
    - `stages` (`rssArticleGet.response.200.result.processing.stages`; object, required)
      - `content` (`rssArticleGet.response.200.result.processing.stages.content`; object, required)
        - `counts` (`rssArticleGet.response.200.result.processing.stages.content.counts`; object, required) — Step counts by status. Custom skills count once they start; the other steps always count.
          - `failed` (`rssArticleGet.response.200.result.processing.stages.content.counts.failed`; integer, required)
          - `not_recorded` (`rssArticleGet.response.200.result.processing.stages.content.counts.not_recorded`; integer, required)
          - `pending` (`rssArticleGet.response.200.result.processing.stages.content.counts.pending`; integer, required)
          - `running` (`rssArticleGet.response.200.result.processing.stages.content.counts.running`; integer, required)
          - `skipped` (`rssArticleGet.response.200.result.processing.stages.content.counts.skipped`; integer, required)
          - `succeeded` (`rssArticleGet.response.200.result.processing.stages.content.counts.succeeded`; integer, required)
          - `total` (`rssArticleGet.response.200.result.processing.stages.content.counts.total`; integer, required)
        - `finished_at` (`rssArticleGet.response.200.result.processing.stages.content.finished_at`; string, required, nullable) — When the stage's last step finished. Null until the stage is done.
        - `started_at` (`rssArticleGet.response.200.result.processing.stages.content.started_at`; string, required, nullable) — When the stage's first step started.
        - `status` (`rssArticleGet.response.200.result.processing.stages.content.status`; string, required) — pending: not started. running: in progress. succeeded: finished, including when there was nothing to extract. failed: stopped without finishing; a later recovery can still finish it. skipped: not run, because it is disabled or an earlier stage failed or was skipped.
          - one of `"pending"`, `"running"`, `"succeeded"`, `"failed"`, `"skipped"`
      - `enrichment` (`rssArticleGet.response.200.result.processing.stages.enrichment`; object, required)
        - `counts` (`rssArticleGet.response.200.result.processing.stages.enrichment.counts`; object, required) — Step counts by status. Custom skills count once they start; the other steps always count.
          - `failed` (`rssArticleGet.response.200.result.processing.stages.enrichment.counts.failed`; integer, required)
          - `not_recorded` (`rssArticleGet.response.200.result.processing.stages.enrichment.counts.not_recorded`; integer, required)
          - `pending` (`rssArticleGet.response.200.result.processing.stages.enrichment.counts.pending`; integer, required)
          - `running` (`rssArticleGet.response.200.result.processing.stages.enrichment.counts.running`; integer, required)
          - `skipped` (`rssArticleGet.response.200.result.processing.stages.enrichment.counts.skipped`; integer, required)
          - `succeeded` (`rssArticleGet.response.200.result.processing.stages.enrichment.counts.succeeded`; integer, required)
          - `total` (`rssArticleGet.response.200.result.processing.stages.enrichment.counts.total`; integer, required)
        - `finished_at` (`rssArticleGet.response.200.result.processing.stages.enrichment.finished_at`; string, required, nullable) — When the stage's last step finished. Null until the stage is done.
        - `started_at` (`rssArticleGet.response.200.result.processing.stages.enrichment.started_at`; string, required, nullable) — When the stage's first step started.
        - `status` (`rssArticleGet.response.200.result.processing.stages.enrichment.status`; string, required) — pending: not started. running: in progress. succeeded: finished, including when there was nothing to extract. failed: stopped without finishing; a later recovery can still finish it. skipped: not run, because it is disabled or an earlier stage failed or was skipped.
          - one of `"pending"`, `"running"`, `"succeeded"`, `"failed"`, `"skipped"`
      - `indicators` (`rssArticleGet.response.200.result.processing.stages.indicators`; object, required)
        - `counts` (`rssArticleGet.response.200.result.processing.stages.indicators.counts`; object, required) — Step counts by status. Custom skills count once they start; the other steps always count.
          - `failed` (`rssArticleGet.response.200.result.processing.stages.indicators.counts.failed`; integer, required)
          - `not_recorded` (`rssArticleGet.response.200.result.processing.stages.indicators.counts.not_recorded`; integer, required)
          - `pending` (`rssArticleGet.response.200.result.processing.stages.indicators.counts.pending`; integer, required)
          - `running` (`rssArticleGet.response.200.result.processing.stages.indicators.counts.running`; integer, required)
          - `skipped` (`rssArticleGet.response.200.result.processing.stages.indicators.counts.skipped`; integer, required)
          - `succeeded` (`rssArticleGet.response.200.result.processing.stages.indicators.counts.succeeded`; integer, required)
          - `total` (`rssArticleGet.response.200.result.processing.stages.indicators.counts.total`; integer, required)
        - `finished_at` (`rssArticleGet.response.200.result.processing.stages.indicators.finished_at`; string, required, nullable) — When the stage's last step finished. Null until the stage is done.
        - `started_at` (`rssArticleGet.response.200.result.processing.stages.indicators.started_at`; string, required, nullable) — When the stage's first step started.
        - `status` (`rssArticleGet.response.200.result.processing.stages.indicators.status`; string, required) — pending: not started. running: in progress. succeeded: finished, including when there was nothing to extract. failed: stopped without finishing; a later recovery can still finish it. skipped: not run, because it is disabled or an earlier stage failed or was skipped.
          - one of `"pending"`, `"running"`, `"succeeded"`, `"failed"`, `"skipped"`
    - `updated_at` (`rssArticleGet.response.200.result.processing.updated_at`; string, required) — When the article's processing last changed.
  - `published_at` (`rssArticleGet.response.200.result.published_at`; string, required, nullable)
  - `read` (`rssArticleGet.response.200.result.read`; boolean, required)
  - `read_at` (`rssArticleGet.response.200.result.read_at`; string, required, nullable)
  - `relevance` (`rssArticleGet.response.200.result.relevance`; object, required, nullable) — Beta. The article's relevance to the account's active Priority Intelligence Requirements. Null when the article has not been scored against them, including when the account has no active PIRs, or has not been scored against the requested pir_id.
    - `band` (`rssArticleGet.response.200.result.relevance.band`; string, required) — Beta. How relevant the article is to a Priority Intelligence Requirement: high, medium, or low. Cloudflare may change the scores behind each band as relevance scoring is calibrated.
      - one of `"low"`, `"medium"`, `"high"`
    - `pir_id` (`rssArticleGet.response.200.result.relevance.pir_id`; string, required) — Beta. The pir_id requested from the article list, or otherwise the account's most relevant active PIR for this article.
      - format: `uuid`
    - `pirs` (`rssArticleGet.response.200.result.relevance.pirs`; array of object, required) — Beta. Every active PIR the article was scored against, most relevant first. Draft and deleted PIRs are excluded.
      - `band` (`rssArticleGet.response.200.result.relevance.pirs.band`; string, required) — Beta. How relevant the article is to a Priority Intelligence Requirement: high, medium, or low. Cloudflare may change the scores behind each band as relevance scoring is calibrated.
        - one of `"low"`, `"medium"`, `"high"`
      - `pir_id` (`rssArticleGet.response.200.result.relevance.pirs.pir_id`; string, required)
        - format: `uuid`
      - `requirement_basis` (`rssArticleGet.response.200.result.relevance.pirs.requirement_basis`; string, required) — Beta. current: scored against the PIR's current requirement. saved: the PIR's structured definition no longer generates a valid requirement, for example because its topic was retired, so the requirement from its last save was scored instead.
        - one of `"current"`, `"saved"`
  - `relevance_coverage` (`rssArticleGet.response.200.result.relevance_coverage`; string, required, nullable) — Beta. Whether relevance and severity reflect the account's current Priority Intelligence Requirements, organization profile, and the article's current content. current: they do. stale: they were scored before a change; articles fetched in the last 7 days are being rescored, older articles keep these scores. pending: not scored yet, fetched in the last 7 days. unavailable: not scored, and will not be scored automatically, because it was fetched more than 7 days ago or processing failed. Updates to managed topics can take up to a day to mark scores stale. Null when the account has no active PIRs or none of its articles has been scored yet.
    - one of `"current"`, `"stale"`, `"pending"`, `"unavailable"`
  - `severity` (`rssArticleGet.response.200.result.severity`; string, required, nullable) — Beta. Intrinsic article severity band, from informational to critical, independent of any organisation or Priority Intelligence Requirement. Null when the account has no active Priority Intelligence Requirements, scoring has not completed, or a historic article has not entered an automatic rescore window.
    - one of `"informational"`, `"low"`, `"medium"`, `"high"`, `"critical"`
  - `source_count` (`rssArticleGet.response.200.result.source_count`; number, required)
  - `summary` (`rssArticleGet.response.200.result.summary`; string, required, nullable) — Persisted enrichment summary. Null until enrichment produces a summary.
  - `summary_r2_key` (`rssArticleGet.response.200.result.summary_r2_key`; string, required, nullable)
  - `tags` (`rssArticleGet.response.200.result.tags`; array of object, required)
    - `applied_by` (`rssArticleGet.response.200.result.tags.applied_by`; string, required)
      - one of `"ai"`, `"analyst"`, `"system"`
    - `categoryId` (`rssArticleGet.response.200.result.tags.categoryId`; string, required, nullable)
      - format: `uuid`
    - `uuid` (`rssArticleGet.response.200.result.tags.uuid`; string, required)
      - format: `uuid`
    - `value` (`rssArticleGet.response.200.result.tags.value`; string, required)
  - `title` (`rssArticleGet.response.200.result.title`; string, required, nullable)
  - `skill_version` (`rssArticleGet.response.200.result.skill_version`; string, optional, nullable)
  - `tag_skill_version` (`rssArticleGet.response.200.result.tag_skill_version`; string, optional, nullable)
- `success` (`rssArticleGet.response.200.success`; boolean, required)
  - one of `true`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-signals/articles/methods/get/index.md
