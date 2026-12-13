---
title: "Update Threat Signals article read status"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Threat Signals article read status

Path: API Reference › Cloudforce One › Threat Signals › Articles

`PATCH /accounts/{account_id}/cloudforce-one/v2/threat-signals/articles/{article_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/threat-signals/articles/{article_id}`

Marks a Threat Signals article as read or unread.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`rssArticleMarkRead.path.account_id`; string, required)
- `article_id` (`rssArticleMarkRead.path.article_id`; string, required) — Threat Signals article UUID
  - format: `uuid`

## Request body

- `read` (`rssArticleMarkRead.read`; boolean, required) — True to mark the article read, false to mark unread.

## Example request

```json
{
  "read": true
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-signals articles edit <article-id> \
    --read
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/threat-signals/articles/$ARTICLE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"read":true}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.cloudforceOne.threatSignals.articles.edit(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: 'account_id', read: true },
);

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.cloudforce_one.threat_signals.articles.edit(
    article_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
    read=True,
)
print(response.id)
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
  response, err := client.CloudforceOne.ThreatSignals.Articles.Edit(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    cloudforce_one.ThreatSignalArticleEditParams{
      AccountID: cloudflare.F("account_id"),
      Read: cloudflare.F(true),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ID)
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
    "published_at": "string",
    "read": true,
    "read_at": "string",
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

- `errors` (`rssArticleMarkRead.response.200.errors`; array of object, required)
  - `message` (`rssArticleMarkRead.response.200.errors.message`; string, required)
- `result` (`rssArticleMarkRead.response.200.result`; object, required)
  - `bullet_points` (`rssArticleMarkRead.response.200.result.bullet_points`; object, required, nullable)
    - `impact` (`rssArticleMarkRead.response.200.result.bullet_points.impact`; string, required)
    - `what_happened` (`rssArticleMarkRead.response.200.result.bullet_points.what_happened`; string, required)
    - `who_affected` (`rssArticleMarkRead.response.200.result.bullet_points.who_affected`; string, required)
  - `content_r2_key` (`rssArticleMarkRead.response.200.result.content_r2_key`; string, required, nullable)
  - `feed_display_name` (`rssArticleMarkRead.response.200.result.feed_display_name`; string, required, nullable)
  - `feed_id` (`rssArticleMarkRead.response.200.result.feed_id`; string, required)
    - format: `uuid`
  - `fetched_at` (`rssArticleMarkRead.response.200.result.fetched_at`; string, required)
  - `id` (`rssArticleMarkRead.response.200.result.id`; string, required)
    - format: `uuid`
  - `indicator_extraction_status` (`rssArticleMarkRead.response.200.result.indicator_extraction_status`; string, required) — Progress of the article's indicator extraction and IOC contextualization run. complete and failed are terminal; unknown means no run has been recorded.
    - one of `"in_progress"`, `"complete"`, `"failed"`, `"unknown"`
  - `link` (`rssArticleMarkRead.response.200.result.link`; string, required, nullable)
  - `metadata` (`rssArticleMarkRead.response.200.result.metadata`; object, required, nullable)
  - `published_at` (`rssArticleMarkRead.response.200.result.published_at`; string, required, nullable)
  - `read` (`rssArticleMarkRead.response.200.result.read`; boolean, required)
  - `read_at` (`rssArticleMarkRead.response.200.result.read_at`; string, required, nullable)
  - `severity` (`rssArticleMarkRead.response.200.result.severity`; string, required, nullable) — Beta. Intrinsic article severity band, from informational to critical, independent of any organisation or Priority Intelligence Requirement. Null when the account has no active Priority Intelligence Requirements, scoring has not completed, or a historic article has not entered an automatic rescore window.
    - one of `"informational"`, `"low"`, `"medium"`, `"high"`, `"critical"`
  - `source_count` (`rssArticleMarkRead.response.200.result.source_count`; number, required)
  - `summary` (`rssArticleMarkRead.response.200.result.summary`; string, required, nullable) — Persisted enrichment summary. Null until enrichment produces a summary.
  - `summary_r2_key` (`rssArticleMarkRead.response.200.result.summary_r2_key`; string, required, nullable)
  - `tags` (`rssArticleMarkRead.response.200.result.tags`; array of object, required)
    - `applied_by` (`rssArticleMarkRead.response.200.result.tags.applied_by`; string, required)
      - one of `"ai"`, `"analyst"`, `"system"`
    - `categoryId` (`rssArticleMarkRead.response.200.result.tags.categoryId`; string, required, nullable)
      - format: `uuid`
    - `uuid` (`rssArticleMarkRead.response.200.result.tags.uuid`; string, required)
      - format: `uuid`
    - `value` (`rssArticleMarkRead.response.200.result.tags.value`; string, required)
  - `title` (`rssArticleMarkRead.response.200.result.title`; string, required, nullable)
  - `skill_version` (`rssArticleMarkRead.response.200.result.skill_version`; string, optional, nullable)
  - `tag_skill_version` (`rssArticleMarkRead.response.200.result.tag_skill_version`; string, optional, nullable)
- `success` (`rssArticleMarkRead.response.200.success`; boolean, required)
  - one of `true`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-signals/articles/methods/edit/index.md
