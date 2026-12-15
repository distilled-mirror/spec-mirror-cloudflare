---
title: "List Threat Signals article indicators"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Threat Signals article indicators

Path: API Reference › Cloudforce One › Threat Signals › Indicators

`GET /accounts/{account_id}/cloudforce-one/v2/threat-signals/indicators`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/threat-signals/indicators`

Lists indicators of compromise extracted from the account's Threat Signals articles.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`rssArticleIndicatorList.path.account_id`; string, required)

## Query parameters

- `feed_id` (`rssArticleIndicatorList.query.feed_id`; string, optional) — Feed UUID filter. Omit to include indicators from every account feed.
  - format: `uuid`
- `article_id` (`rssArticleIndicatorList.query.article_id`; string, optional) — Article UUID filter. Omit to include indicators from every article.
  - format: `uuid`
- `value` (`rssArticleIndicatorList.query.value`; string, optional) — Exact indicator value filter, for example `evil.example` or a full URL. Unlike `search`, it matches the whole value only.
  - maxLength: `2048` · minLength: `1`
- `search` (`rssArticleIndicatorList.query.search`; string, optional) — NFC-normalized and trimmed, case-insensitive literal substring search of indicator values. Requires 3–500 Unicode code points; the upper code-point bound is described here because OpenAPI string length cannot precisely express it without imposing UTF-16 semantics.
- `per_page` (`rssArticleIndicatorList.query.per_page`; integer, optional) — Number of indicators per cursor page, from 1 to 100. Defaults to 20.
  - maximum: `100` · minimum: `1` · default: `20`
- `sort` (`rssArticleIndicatorList.query.sort`; string, optional) — Sort by id. Use id for ascending or -id for descending order; defaults to id.
  - pattern: `^-?(id)$` · default: `"id"`
- `include_total` (`rssArticleIndicatorList.query.include_total`; boolean, optional) — When true on the first page, count matching indicators and return an exact total. Defaults to false; cursor pages do not recalculate totals.
  - default: `false`
- `cursor` (`rssArticleIndicatorList.query.cursor`; string, optional) — Opaque cursor from the previous response's `pagination.cursor`. When provided, page size, ordering, and filters come from the cursor. Sending `per_page`, `sort`, `include_total`, `feed_id`, `article_id`, `value`, or `search` alongside it returns a 400 `CursorFilterConflictError`.
  - minLength: `1`

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-signals indicators list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/threat-signals/indicators \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const indicators = await client.cloudforceOne.threatSignals.indicators.list({
  account_id: 'account_id',
});

console.log(indicators.indicators);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
indicators = client.cloudforce_one.threat_signals.indicators.list(
    account_id="account_id",
)
print(indicators.indicators)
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
  indicators, err := client.CloudforceOne.ThreatSignals.Indicators.List(context.TODO(), cloudforce_one.ThreatSignalIndicatorListParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", indicators.Indicators)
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
    "indicators": [
      {
        "article_id": "e4aad634-3311-4e79-b165-3911549b3b29",
        "article_title": "string",
        "dataset_id": "string",
        "event": {
          "id": "string",
          "published_at": "string"
        },
        "feed_display_name": "string",
        "feed_id": "9369c69c-ec8e-4e41-ac71-b17373635837",
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "observed_at": "string",
        "type": "string",
        "value": "string"
      }
    ],
    "pagination": {
      "count": 0,
      "cursor": "string",
      "has_more": true,
      "page": 1,
      "per_page": 1,
      "total_count": 0,
      "total_count_is_exact": true
    }
  },
  "success": true
}
```

- `errors` (`rssArticleIndicatorList.response.200.errors`; array of object, required)
  - `message` (`rssArticleIndicatorList.response.200.errors.message`; string, required)
- `result` (`rssArticleIndicatorList.response.200.result`; object, required)
  - `indicators` (`rssArticleIndicatorList.response.200.result.indicators`; array of object, required)
    - `article_id` (`rssArticleIndicatorList.response.200.result.indicators.article_id`; string, required)
      - format: `uuid`
    - `article_title` (`rssArticleIndicatorList.response.200.result.indicators.article_title`; string, required, nullable)
    - `dataset_id` (`rssArticleIndicatorList.response.200.result.indicators.dataset_id`; string, required, nullable) — Threat Events dataset identifier for navigating from this indicator. Null when the account feeds dataset mapping is unavailable.
    - `event` (`rssArticleIndicatorList.response.200.result.indicators.event`; object, required, nullable) — Beta. The Threat Event that carried this indicator for this article, and when. Null when none did or it is not recorded.
      - `id` (`rssArticleIndicatorList.response.200.result.indicators.event.id`; string, required)
      - `published_at` (`rssArticleIndicatorList.response.200.result.indicators.event.published_at`; string, required)
    - `feed_display_name` (`rssArticleIndicatorList.response.200.result.indicators.feed_display_name`; string, required, nullable)
    - `feed_id` (`rssArticleIndicatorList.response.200.result.indicators.feed_id`; string, required)
      - format: `uuid`
    - `id` (`rssArticleIndicatorList.response.200.result.indicators.id`; string, required)
      - format: `uuid`
    - `observed_at` (`rssArticleIndicatorList.response.200.result.indicators.observed_at`; string, required, nullable) — Beta. When this article first mentioned the indicator; reprocessing keeps it. Null when not recorded.
    - `type` (`rssArticleIndicatorList.response.200.result.indicators.type`; string, required)
    - `value` (`rssArticleIndicatorList.response.200.result.indicators.value`; string, required)
  - `pagination` (`rssArticleIndicatorList.response.200.result.pagination`; object, required)
    - `count` (`rssArticleIndicatorList.response.200.result.pagination.count`; integer, required)
      - minimum: `0`
    - `cursor` (`rssArticleIndicatorList.response.200.result.pagination.cursor`; string, required, nullable)
    - `has_more` (`rssArticleIndicatorList.response.200.result.pagination.has_more`; boolean, required)
    - `page` (`rssArticleIndicatorList.response.200.result.pagination.page`; integer, required) — Ordinal of this cursor page; not a total-results offset.
      - minimum: `1`
    - `per_page` (`rssArticleIndicatorList.response.200.result.pagination.per_page`; integer, required)
      - maximum: `100` · minimum: `1`
    - `total_count` (`rssArticleIndicatorList.response.200.result.pagination.total_count`; integer, required, nullable)
      - minimum: `0`
    - `total_count_is_exact` (`rssArticleIndicatorList.response.200.result.pagination.total_count_is_exact`; boolean, required)
- `success` (`rssArticleIndicatorList.response.200.success`; boolean, required)
  - one of `true`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-signals/indicators/methods/list/index.md
