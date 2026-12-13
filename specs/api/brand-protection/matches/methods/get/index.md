---
title: "List domain matches"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List domain matches

Path: API Reference › Brand Protection › Matches

`GET /accounts/{account_id}/cloudforce-one/v2/brand-protection/domain/matches`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/brand-protection/domain/matches`

Lists domains that matched one or more saved domain queries, most recently matched first by default. When you pass several comma-separated `query_id` values, matches are deduplicated by domain and each match includes a `match_details` array with per-query dismissed state. Set `include_domain_id=true` to get the `domain_id` needed to dismiss or undismiss a match.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`, `Intel Write`, `Intel Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_DomainMatchList.path.account_id`; string, required)
  - minLength: `1`

## Query parameters

- `query_id` (`get_DomainMatchList.query.query_id`; array of string, required) — ID of a domain query, or a comma-separated list of domain query IDs. When you pass several IDs, matches are deduplicated by domain and each match includes a `match_details` array with per-query metadata and dismissed state.
- `offset` (`get_DomainMatchList.query.offset`; string, optional) — Number of matches to skip, for pagination. Defaults to 0.
  - default: `"0"`
- `limit` (`get_DomainMatchList.query.limit`; string, optional) — Maximum number of matches to return. Defaults to 50.
  - default: `"50"`
- `include_domain_id` (`get_DomainMatchList.query.include_domain_id`; string, optional) — Set to `true` to include `domain_id` on each match. Required to dismiss or undismiss a match. Defaults to `false`.
  - default: `"false"`
- `include_dismissed` (`get_DomainMatchList.query.include_dismissed`; string, optional) — Set to `false` to exclude dismissed matches. Dismissed matches are included when this is omitted or `true`.
- `domain_search` (`get_DomainMatchList.query.domain_search`; string, optional) — Return only matches whose domain contains this text (case-insensitive).
- `quality` (`get_DomainMatchList.query.quality`; string, optional) — Filter matches by quality. Options: 'high' or 'low'
  - one of `"high"`, `"low"`
- `orderBy` (`get_DomainMatchList.query.orderBy`; string, optional) — Field to sort by: `domain`, `first_seen`, or `registrar`. Defaults to `first_seen`.
  - one of `"domain"`, `"first_seen"`, `"registrar"`
- `order` (`get_DomainMatchList.query.order`; string, optional) — Sort direction: `asc` or `desc`. Defaults to `desc`. For single-query requests, `asc` applies only when `orderBy` is set.
  - one of `"asc"`, `"desc"`

## Code samples

### cf CLI

```cf
cf brand-protection matches get \
    --query-id <query-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/brand-protection/domain/matches \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "query_id=$QUERY_ID"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const match = await client.brandProtection.v2.matches.get({
  account_id: 'x',
  query_id: ['string'],
});

console.log(match.matches);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
match = client.brand_protection.v2.matches.get(
    account_id="x",
    query_id=["string"],
)
print(match.matches)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/brand_protection"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  match, err := client.BrandProtection.V2.Matches.Get(context.TODO(), brand_protection.V2MatchGetParams{
    AccountID: cloudflare.F("x"),
    QueryID: cloudflare.F([]string{"string"}),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", match.Matches)
}

```

## Responses

### 200

Successfully retrieved query matches

#### Example

```json
{
  "daily_limit": {
    "limit": 0,
    "reached": true,
    "remaining": 0,
    "resets_at": "2019-08-24T14:15:22Z",
    "used": 0
  },
  "matches": [
    {
      "ai_verdict": "confirmed",
      "dismissed": true,
      "domain": "string",
      "domain_id": 0,
      "edit_distance": 0,
      "first_seen": "string",
      "match_category": "string",
      "match_details": [
        {
          "ai_verdict": "confirmed",
          "dismissed": true,
          "edit_distance": 0,
          "match_category": "string",
          "match_id": 0,
          "quality": "high",
          "query_id": 0,
          "query_tag": "string"
        }
      ],
      "public_scans": {
        "submission_id": "string"
      },
      "quality": "high",
      "registrar": "string",
      "scan_status": "string",
      "scan_submission_id": 0,
      "source": "string"
    }
  ],
  "total": 0
}
```

- `daily_limit` (`get_DomainMatchList.response.200.daily_limit`; object, required, nullable) — The account's daily new-match limit. `null` when no limit applies or it couldn't be read. Updates to matches already stored are never limited.
  - `limit` (`get_DomainMatchList.response.200.daily_limit.limit`; integer, required) — New matches this account can store per UTC day.
    - minimum: `0`
  - `reached` (`get_DomainMatchList.response.200.daily_limit.reached`; boolean, required) — True once today's limit is reached; new matches are not stored until `resets_at`.
  - `remaining` (`get_DomainMatchList.response.200.daily_limit.remaining`; integer, required) — New matches the account can still store today.
    - minimum: `0`
  - `resets_at` (`get_DomainMatchList.response.200.daily_limit.resets_at`; string, required) — Next 00:00 UTC, when the daily count resets.
    - format: `date-time`
  - `used` (`get_DomainMatchList.response.200.daily_limit.used`; integer, required) — New matches stored so far today (UTC).
    - minimum: `0`
- `matches` (`get_DomainMatchList.response.200.matches`; array of object, required)
  - `ai_verdict` (`get_DomainMatchList.response.200.matches.ai_verdict`; string, required, nullable)
    - one of `"confirmed"`, `"rejected"`, `"unavailable"`, `"not_sent"`
  - `domain` (`get_DomainMatchList.response.200.matches.domain`; string, required) — The matched domain name.
  - `edit_distance` (`get_DomainMatchList.response.200.matches.edit_distance`; integer, required, nullable)
  - `first_seen` (`get_DomainMatchList.response.200.matches.first_seen`; string, required) — When the domain was matched. For multi-query requests, the most recent match time across the requested queries.
  - `match_category` (`get_DomainMatchList.response.200.matches.match_category`; string, required, nullable)
  - `public_scans` (`get_DomainMatchList.response.200.matches.public_scans`; object, required, nullable)
    - `submission_id` (`get_DomainMatchList.response.200.matches.public_scans.submission_id`; string, required)
  - `quality` (`get_DomainMatchList.response.200.matches.quality`; string, required)
    - one of `"high"`, `"low"`
  - `registrar` (`get_DomainMatchList.response.200.matches.registrar`; string, required, nullable) — Registrar of the matched domain, if known.
  - `scan_status` (`get_DomainMatchList.response.200.matches.scan_status`; string, required)
  - `scan_submission_id` (`get_DomainMatchList.response.200.matches.scan_submission_id`; integer, required, nullable)
  - `source` (`get_DomainMatchList.response.200.matches.source`; string, required, nullable)
  - `dismissed` (`get_DomainMatchList.response.200.matches.dismissed`; boolean, optional) — Whether the match is dismissed. Only present for single-query requests. For multi-query requests, use the dismissed field in each match_details entry.
  - `domain_id` (`get_DomainMatchList.response.200.matches.domain_id`; integer, optional) — ID of the matched domain. Present only when `include_domain_id=true`. Use it with `query_id` to dismiss or undismiss the match.
  - `match_details` (`get_DomainMatchList.response.200.matches.match_details`; array of object, optional) — Per-match detail objects with query metadata and individual dismissed state. Only present when multiple query_ids are requested.
    - `ai_verdict` (`get_DomainMatchList.response.200.matches.match_details.ai_verdict`; string, required, nullable)
      - one of `"confirmed"`, `"rejected"`, `"unavailable"`, `"not_sent"`
    - `dismissed` (`get_DomainMatchList.response.200.matches.match_details.dismissed`; boolean, required) — Individual dismissed state for this specific match.
    - `edit_distance` (`get_DomainMatchList.response.200.matches.match_details.edit_distance`; integer, required, nullable)
    - `match_category` (`get_DomainMatchList.response.200.matches.match_details.match_category`; string, required, nullable)
    - `match_id` (`get_DomainMatchList.response.200.matches.match_details.match_id`; integer, required) — ID of the match. Accepted by the legacy `match_ids` format.
    - `quality` (`get_DomainMatchList.response.200.matches.match_details.quality`; string, required)
      - one of `"high"`, `"low"`
    - `query_id` (`get_DomainMatchList.response.200.matches.match_details.query_id`; integer, required) — ID of the domain query that produced this match.
    - `query_tag` (`get_DomainMatchList.response.200.matches.match_details.query_tag`; string, required, nullable) — Tag associated with the query, if one exists.
- `total` (`get_DomainMatchList.response.200.total`; integer, required) — Number of matching domains available for pagination. For requests with several `query_id` values, matches are deduplicated from at most 5,000 query-domain rows, so `total` can be lower than the actual number of matches.
  - minimum: `0`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/brand-protection/matches/methods/get/index.md
