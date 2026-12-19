---
title: "List Threat Signals articles"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Threat Signals articles

Path: API Reference › Cloudforce One › Threat Signals › Articles

`GET /accounts/{account_id}/cloudforce-one/v2/threat-signals/articles`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/threat-signals/articles`

Lists articles from the account's Threat Signals feeds.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`rssArticleList.path.account_id`; string, required)

## Query parameters

- `cursor` (`rssArticleList.query.cursor`; string, optional) — Opaque cursor from a previous response's `next_cursor`. When provided, pagination, ordering, totals, and article filters come from the cursor. Sending `per_page`, `sort`, `include_total`, or any article filter alongside it returns a 400 `CursorFilterConflictError`.
  - minLength: `1`
- `per_page` (`rssArticleList.query.per_page`; integer, optional) — Number of articles per cursor page, from 1 to 100. Defaults to 20.
  - maximum: `100` · minimum: `1` · default: `20`
- `feed_id` (`rssArticleList.query.feed_id`; array of string, optional) — Repeatable feed UUID filter. An article matches any selected feed. Omit to include articles from every account feed.
  - example: `["550e8400-e29b-41d4-a716-446655440000"]`
- `article_id` (`rssArticleList.query.article_id`; array of string, optional) — Repeatable article UUID filter. Returns the union of matching account-owned articles; use this to list every Threat Signals article referenced by an indicator's sources.
  - example: `["550e8400-e29b-41d4-a716-446655440000","660e8400-e29b-41d4-a716-446655440000"]`
- `read` (`rssArticleList.query.read`; boolean, optional) — Filter by read state. Accepts true, false, 1, or 0; omit to include read and unread articles.
- `tag_id` (`rssArticleList.query.tag_id`; array of string, optional) — Repeatable tag UUID filter. An article matches any selected tag.
  - example: `["550e8400-e29b-41d4-a716-446655440000"]`
- `tag_category_id` (`rssArticleList.query.tag_category_id`; array of string, optional) — Repeatable tag-category UUID filter. An article matches any selected category; when tag_id is also present, the tag and category groups are ANDed.
  - example: `["660e8400-e29b-41d4-a716-446655440000"]`
- `tag` (`rssArticleList.query.tag`; string, optional, deprecated) — Legacy human-readable tag-value filter. Ignored when tag_id is supplied; prefer tag_id.
- `tag_category` (`rssArticleList.query.tag_category`; string, optional, deprecated) — Legacy category-name disambiguator for tag. It has no effect without tag; prefer tag_category_id.
- `include_total` (`rssArticleList.query.include_total`; boolean, optional) — When true on the first page, count matching articles and return an exact total. Defaults to false; cursor pages do not recalculate totals.
  - default: `false`
- `search` (`rssArticleList.query.search`; string, optional) — NFC-normalized, trimmed literal substring filter on article titles; ASCII case-insensitive, from 1 to 500 characters.
  - maxLength: `500` · minLength: `1`
- `published_after` (`rssArticleList.query.published_after`; string, optional) — Include articles published at or after this ISO 8601 date-time with Z or a numeric UTC offset; normalized to UTC.
  - format: `date-time`
- `published_before` (`rssArticleList.query.published_before`; string, optional) — Include articles published at or before this ISO 8601 date-time with Z or a numeric UTC offset; normalized to UTC.
  - format: `date-time`
- `fetched_after` (`rssArticleList.query.fetched_after`; string, optional) — Include articles fetched at or after this ISO 8601 date-time with Z or a numeric UTC offset; normalized to UTC.
  - format: `date-time`
- `fetched_before` (`rssArticleList.query.fetched_before`; string, optional) — Include articles fetched at or before this ISO 8601 date-time with Z or a numeric UTC offset; normalized to UTC.
  - format: `date-time`
- `feed_category` (`rssArticleList.query.feed_category`; string, optional) — Exact match, after trimming, on a feed's `category_id` or the legacy free-form category of an older feed. Omit to include every category. To filter by several categories, use feed_category_id.
- `feed_category_id` (`rssArticleList.query.feed_category_id`; array of string, optional) — Repeatable feed category UUID filter, using the ids from the feed categories list. An article matches when its feed has any selected category; feeds without a category never match.
  - example: `["b12a0fd6-f7b9-5393-9ef3-f888d506c550"]`
- `source_type` (`rssArticleList.query.source_type`; string, optional) — Filter by curated or custom feed source. Omit to include both source types.
  - one of `"curated"`, `"custom"`
- `tag_applied_by` (`rssArticleList.query.tag_applied_by`; string, optional) — Assignment provenance filter. When combined with tag_id or tag_category_id, the matching assignment must have this provenance.
  - one of `"ai"`, `"analyst"`, `"system"`
- `pir_id` (`rssArticleList.query.pir_id`; string, optional) — Beta. Active Priority Intelligence Requirement to report, filter, and sort relevance by. Omit to use each article's most relevant active PIR. Returns a 400 error unless the PIR is active.
  - format: `uuid`
- `min_relevance` (`rssArticleList.query.min_relevance`; string, optional) — Beta. Return only articles at or above this relevance band for pir_id, or for any active PIR when pir_id is omitted. Excludes articles that have not been scored.
  - one of `"low"`, `"medium"`, `"high"`
- `severity` (`rssArticleList.query.severity`; array of string, optional) — Beta. Repeatable intrinsic severity band filter. An article matches any selected band, the band reported as its severity. Excludes articles without a severity. Like the severity field, severity is reported only while the account has an active Priority Intelligence Requirement; otherwise no articles match.
  - example: `["high","critical"]`
- `sort` (`rssArticleList.query.sort`; string, optional) — Sort by fetched_at, published_at, title, or relevance (beta). Prefix the field with - for descending order; defaults to -fetched_at. -relevance lists the most relevant articles first, by pir_id or by each article's most relevant active PIR, with unscored articles last.
  - pattern: `^-?(fetched_at|published_at|title|relevance)$` · default: `"-fetched_at"`

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-signals articles list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/threat-signals/articles \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const articles = await client.cloudforceOne.threatSignals.articles.list({
  account_id: 'account_id',
});

console.log(articles.articles);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
articles = client.cloudforce_one.threat_signals.articles.list(
    account_id="account_id",
)
print(articles.articles)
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
  articles, err := client.CloudforceOne.ThreatSignals.Articles.List(context.TODO(), cloudforce_one.ThreatSignalArticleListParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", articles.Articles)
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
    "articles": [
      {
        "dataset_id": "string",
        "event_id": "string",
        "feed_display_name": "string",
        "feed_id": "9369c69c-ec8e-4e41-ac71-b17373635837",
        "fetched_at": "string",
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "link": "string",
        "processing": {
          "content": "pending",
          "done": true,
          "enrichment": "pending",
          "indicators": "pending"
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
        "summary": "string",
        "tags": [
          {
            "applied_by": "ai",
            "categoryId": "337f5e5d-288b-40d5-be14-901cc3acacc0",
            "uuid": "095be615-a8ad-4c33-8e9c-c7612fbf6c9f",
            "value": "string"
          }
        ],
        "title": "string"
      }
    ],
    "has_more": true,
    "next_cursor": "string",
    "total_count": 0,
    "total_count_is_exact": true
  },
  "success": true
}
```

- `errors` (`rssArticleList.response.200.errors`; array of object, required)
  - `message` (`rssArticleList.response.200.errors.message`; string, required)
- `result` (`rssArticleList.response.200.result`; object, required)
  - `articles` (`rssArticleList.response.200.result.articles`; array of object, required)
    - `dataset_id` (`rssArticleList.response.200.result.articles.dataset_id`; string, required, nullable) — Threat Events dataset identifier for the article redirect. Null when the account feeds dataset mapping is unavailable.
    - `event_id` (`rssArticleList.response.200.result.articles.event_id`; string, required, nullable) — Threat Events event identifier associated with this article for a UI redirect. Null when no event has been linked.
    - `feed_display_name` (`rssArticleList.response.200.result.articles.feed_display_name`; string, required, nullable)
    - `feed_id` (`rssArticleList.response.200.result.articles.feed_id`; string, required)
      - format: `uuid`
    - `fetched_at` (`rssArticleList.response.200.result.articles.fetched_at`; string, required)
    - `id` (`rssArticleList.response.200.result.articles.id`; string, required)
      - format: `uuid`
    - `link` (`rssArticleList.response.200.result.articles.link`; string, required, nullable)
    - `processing` (`rssArticleList.response.200.result.articles.processing`; object, required, nullable) — Processing status of each stage. content runs first, then indicators and enrichment. Null when it could not be read.
      - `content` (`rssArticleList.response.200.result.articles.processing.content`; string, required) — pending: not started. running: in progress. succeeded: finished, including when there was nothing to extract. failed: stopped without finishing; a later recovery can still finish it. skipped: not run, because it is disabled or an earlier stage failed or was skipped.
        - one of `"pending"`, `"running"`, `"succeeded"`, `"failed"`, `"skipped"`
      - `done` (`rssArticleList.response.200.result.articles.processing.done`; boolean, required) — True when every stage succeeded, failed or was skipped. Clients can stop polling then.
      - `enrichment` (`rssArticleList.response.200.result.articles.processing.enrichment`; string, required) — pending: not started. running: in progress. succeeded: finished, including when there was nothing to extract. failed: stopped without finishing; a later recovery can still finish it. skipped: not run, because it is disabled or an earlier stage failed or was skipped.
        - one of `"pending"`, `"running"`, `"succeeded"`, `"failed"`, `"skipped"`
      - `indicators` (`rssArticleList.response.200.result.articles.processing.indicators`; string, required) — pending: not started. running: in progress. succeeded: finished, including when there was nothing to extract. failed: stopped without finishing; a later recovery can still finish it. skipped: not run, because it is disabled or an earlier stage failed or was skipped.
        - one of `"pending"`, `"running"`, `"succeeded"`, `"failed"`, `"skipped"`
    - `published_at` (`rssArticleList.response.200.result.articles.published_at`; string, required, nullable)
    - `read` (`rssArticleList.response.200.result.articles.read`; boolean, required)
    - `read_at` (`rssArticleList.response.200.result.articles.read_at`; string, required, nullable)
    - `relevance` (`rssArticleList.response.200.result.articles.relevance`; object, required, nullable) — Beta. The article's relevance to the account's active Priority Intelligence Requirements. Null when the article has not been scored against them, including when the account has no active PIRs, or has not been scored against the requested pir_id.
      - `band` (`rssArticleList.response.200.result.articles.relevance.band`; string, required) — Beta. How relevant the article is to a Priority Intelligence Requirement: high, medium, or low. Cloudflare may change the scores behind each band as relevance scoring is calibrated.
        - one of `"low"`, `"medium"`, `"high"`
      - `pir_id` (`rssArticleList.response.200.result.articles.relevance.pir_id`; string, required) — Beta. The pir_id requested from the article list, or otherwise the account's most relevant active PIR for this article.
        - format: `uuid`
      - `pirs` (`rssArticleList.response.200.result.articles.relevance.pirs`; array of object, required) — Beta. Every active PIR the article was scored against, most relevant first. Draft and deleted PIRs are excluded.
        - `band` (`rssArticleList.response.200.result.articles.relevance.pirs.band`; string, required) — Beta. How relevant the article is to a Priority Intelligence Requirement: high, medium, or low. Cloudflare may change the scores behind each band as relevance scoring is calibrated.
          - one of `"low"`, `"medium"`, `"high"`
        - `pir_id` (`rssArticleList.response.200.result.articles.relevance.pirs.pir_id`; string, required)
          - format: `uuid`
        - `requirement_basis` (`rssArticleList.response.200.result.articles.relevance.pirs.requirement_basis`; string, required) — Beta. current: scored against the PIR's current requirement. saved: the PIR's structured definition no longer generates a valid requirement, for example because its topic was retired, so the requirement from its last save was scored instead.
          - one of `"current"`, `"saved"`
    - `relevance_coverage` (`rssArticleList.response.200.result.articles.relevance_coverage`; string, required, nullable) — Beta. Whether relevance and severity reflect the account's current Priority Intelligence Requirements, organization profile, and the article's current content. current: they do. stale: they were scored before a change; articles fetched in the last 7 days are being rescored, older articles keep these scores. pending: not scored yet, fetched in the last 7 days. unavailable: not scored, and will not be scored automatically, because it was fetched more than 7 days ago or processing failed. Updates to managed topics can take up to a day to mark scores stale. Null when the account has no active PIRs or none of its articles has been scored yet.
      - one of `"current"`, `"stale"`, `"pending"`, `"unavailable"`
    - `severity` (`rssArticleList.response.200.result.articles.severity`; string, required, nullable) — Beta. Intrinsic article severity band, from informational to critical, independent of any organisation or Priority Intelligence Requirement. Null when the account has no active Priority Intelligence Requirements, scoring has not completed, or a historic article has not entered an automatic rescore window.
      - one of `"informational"`, `"low"`, `"medium"`, `"high"`, `"critical"`
    - `summary` (`rssArticleList.response.200.result.articles.summary`; string, required, nullable) — Persisted enrichment summary. Null until enrichment produces a summary.
    - `tags` (`rssArticleList.response.200.result.articles.tags`; array of object, required)
      - `applied_by` (`rssArticleList.response.200.result.articles.tags.applied_by`; string, required)
        - one of `"ai"`, `"analyst"`, `"system"`
      - `categoryId` (`rssArticleList.response.200.result.articles.tags.categoryId`; string, required, nullable)
        - format: `uuid`
      - `uuid` (`rssArticleList.response.200.result.articles.tags.uuid`; string, required)
        - format: `uuid`
      - `value` (`rssArticleList.response.200.result.articles.tags.value`; string, required)
    - `title` (`rssArticleList.response.200.result.articles.title`; string, required, nullable)
  - `has_more` (`rssArticleList.response.200.result.has_more`; boolean, required)
  - `next_cursor` (`rssArticleList.response.200.result.next_cursor`; string, required, nullable)
  - `total_count` (`rssArticleList.response.200.result.total_count`; number, required, nullable)
  - `total_count_is_exact` (`rssArticleList.response.200.result.total_count_is_exact`; boolean, required)
- `success` (`rssArticleList.response.200.success`; boolean, required)
  - one of `true`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-signals/articles/methods/list/index.md
