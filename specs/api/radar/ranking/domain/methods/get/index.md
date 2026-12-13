---
title: "Get domain rank details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get domain rank details

Path: API Reference › Radar › Ranking › Domain

`GET /radar/ranking/domain/{domain}`

URL: `https://api.cloudflare.com/client/v4/radar/ranking/domain/{domain}`

Retrieves domain rank details. Cloudflare provides an ordered rank for the top 100 domains, but for the remainder it only provides ranking buckets like top 200 thousand, top one million, etc.. These are available through Radar datasets endpoints.

Accepted token permissions (at least one required): `User Details Write`, `User Details Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `domain` (`radar-get-ranking-domain-details.path.domain`; string, required) — Domain name.
  - pattern: `^(([a-zA-Z0-9]|[a-zA-Z0-9][a-zA-Z0-9-]*[a-zA-Z0-9])\.)*([A-Za-z0-9]|[A-Za-z0-9][a-zA-Z0-9-]*[A-Za-z0-9])$` · example: `"google.com"`

## Query parameters

- `limit` (`radar-get-ranking-domain-details.query.limit`; integer, optional) — Limits the number of objects returned in the response.
  - minimum: `0` · default: `5` · example: `5`
- `rankingType` (`radar-get-ranking-domain-details.query.rankingType`; string, optional) — The ranking type.
  - one of `"POPULAR"`, `"TRENDING_RISE"`, `"TRENDING_STEADY"` · default: `"POPULAR"` · example: `"POPULAR"`
- `name` (`radar-get-ranking-domain-details.query.name`; array of string, optional) — Array of names used to label the series in the response.
- `includeTopLocations` (`radar-get-ranking-domain-details.query.includeTopLocations`; boolean, optional) — Includes top locations in the response.
- `date` (`radar-get-ranking-domain-details.query.date`; array of string, optional) — Filters results by the specified array of dates.
  - example: `"2022-09-19T00:00:00Z"`
- `format` (`radar-get-ranking-domain-details.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"json"`

## Code samples

### cf CLI

```cf
cf radar ranking domain get <domain>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/ranking/domain/$DOMAIN \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const domain = await client.radar.ranking.domain.get('google.com');

console.log(domain.details_0);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
domain = client.radar.ranking.domain.get(
    domain="google.com",
)
print(domain.details_0)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/radar"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  domain, err := client.Radar.Ranking.Domain.Get(
    context.TODO(),
    "google.com",
    radar.RankingDomainGetParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", domain.Details0)
}

```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "details_0": {
      "bucket": "2000",
      "categories": [
        {
          "id": 81,
          "name": "Content Servers",
          "superCategoryId": 26
        }
      ],
      "rank": 3,
      "top_locations": [
        {
          "locationCode": "US",
          "locationName": "United States",
          "rank": 1
        }
      ]
    },
    "meta": {
      "dateRange": [
        {
          "endTime": "2022-09-17T10:22:57.555Z",
          "startTime": "2022-09-16T10:22:57.555Z"
        }
      ]
    }
  },
  "success": true
}
```

- `result` (`radar-get-ranking-domain-details.response.200.result`; object, required)
  - `details_0` (`radar-get-ranking-domain-details.response.200.result.details_0`; object, required)
    - `categories` (`radar-get-ranking-domain-details.response.200.result.details_0.categories`; array of object, required)
      - `id` (`radar-get-ranking-domain-details.response.200.result.details_0.categories.id`; integer, required)
        - example: `81`
      - `name` (`radar-get-ranking-domain-details.response.200.result.details_0.categories.name`; string, required)
        - example: `"Content Servers"`
      - `superCategoryId` (`radar-get-ranking-domain-details.response.200.result.details_0.categories.superCategoryId`; integer, required)
        - example: `26`
    - `bucket` (`radar-get-ranking-domain-details.response.200.result.details_0.bucket`; string, optional) — Only available in POPULAR ranking for the most recent ranking.
      - example: `"2000"`
    - `rank` (`radar-get-ranking-domain-details.response.200.result.details_0.rank`; integer, optional)
      - example: `3`
    - `top_locations` (`radar-get-ranking-domain-details.response.200.result.details_0.top_locations`; array of object, optional)
      - `locationCode` (`radar-get-ranking-domain-details.response.200.result.details_0.top_locations.locationCode`; string, required)
        - example: `"US"`
      - `locationName` (`radar-get-ranking-domain-details.response.200.result.details_0.top_locations.locationName`; string, required)
        - example: `"United States"`
      - `rank` (`radar-get-ranking-domain-details.response.200.result.details_0.top_locations.rank`; integer, required)
        - example: `1`
  - `meta` (`radar-get-ranking-domain-details.response.200.result.meta`; object, required)
    - `dateRange` (`radar-get-ranking-domain-details.response.200.result.meta.dateRange`; array of object, required)
      - `endTime` (`radar-get-ranking-domain-details.response.200.result.meta.dateRange.endTime`; string, required) — Adjusted end of date range.
        - format: `date-time` · example: `"2022-09-17T10:22:57.555Z"`
      - `startTime` (`radar-get-ranking-domain-details.response.200.result.meta.dateRange.startTime`; string, required) — Adjusted start of date range.
        - format: `date-time` · example: `"2022-09-16T10:22:57.555Z"`
- `success` (`radar-get-ranking-domain-details.response.200.success`; boolean, required)
  - example: `true`

### 400

Bad request.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`radar-get-ranking-domain-details.response.400.errors`; array of object, required)
  - `message` (`radar-get-ranking-domain-details.response.400.errors.message`; string, required)
- `result` (`radar-get-ranking-domain-details.response.400.result`; object, required)
- `success` (`radar-get-ranking-domain-details.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/ranking/domain/methods/get/index.md
