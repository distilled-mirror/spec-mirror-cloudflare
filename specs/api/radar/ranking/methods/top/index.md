---
title: "Get top or trending domains"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get top or trending domains

Path: API Reference › Radar › Ranking

`GET /radar/ranking/top`

URL: `https://api.cloudflare.com/client/v4/radar/ranking/top`

Retrieves the top or trending domains based on their rank. Popular domains are domains of broad appeal based on how people use the Internet. Trending domains are domains that are generating a surge in interest. For more information on top domains, see https://blog.cloudflare.com/radar-domain-rankings/.

Accepted token permissions (at least one required): `User Details Write`, `User Details Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Query parameters

- `limit` (`radar-get-ranking-top-domains.query.limit`; integer, optional) — Limits the number of objects returned in the response.
  - example: `5`
- `name` (`radar-get-ranking-top-domains.query.name`; array of string, optional) — Array of names used to label the series in the response.
- `location` (`radar-get-ranking-top-domains.query.location`; array of string, optional) — Filters results by location. Specify a comma-separated list of alpha-2 location codes.
  - example: `"US"`
- `domainCategory` (`radar-get-ranking-top-domains.query.domainCategory`; array of string, optional) — Filters results by domain category.
  - example: `["News & Media"]`
- `date` (`radar-get-ranking-top-domains.query.date`; array of string, optional) — Filters results by the specified array of dates.
  - example: `"2022-09-19T00:00:00Z"`
- `rankingType` (`radar-get-ranking-top-domains.query.rankingType`; string, optional) — The ranking type.
  - one of `"POPULAR"`, `"TRENDING_RISE"`, `"TRENDING_STEADY"` · default: `"POPULAR"` · example: `"POPULAR"`
- `format` (`radar-get-ranking-top-domains.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"json"`

## Code samples

### cf CLI

```cf
cf radar ranking top
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/ranking/top \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.radar.ranking.top();

console.log(response.meta);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.radar.ranking.top()
print(response.meta)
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
  response, err := client.Radar.Ranking.Top(context.TODO(), radar.RankingTopParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Meta)
}

```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "meta": {
      "confidenceInfo": {
        "annotations": [
          {
            "dataSource": "ALL",
            "description": "Cable cut in Tonga",
            "endDate": "2019-08-24T14:15:22Z",
            "eventType": "GENERAL",
            "isInstantaneous": true,
            "linkedUrl": "http://example.com",
            "startDate": "2019-08-24T14:15:22Z",
            "tags": [
              "BOT_CLASS"
            ]
          }
        ],
        "level": 0
      },
      "dateRange": [
        {
          "endTime": "2022-09-17T10:22:57.555Z",
          "startTime": "2022-09-16T10:22:57.555Z"
        }
      ],
      "lastUpdated": "2019-08-24T14:15:22Z",
      "normalization": "PERCENTAGE",
      "top_0": {
        "date": "2019-08-24"
      },
      "units": [
        {
          "name": "*",
          "value": "requests"
        }
      ]
    },
    "top_0": [
      {
        "categories": [
          {
            "id": 81,
            "name": "Content Servers",
            "superCategoryId": 26
          }
        ],
        "domain": "google.com",
        "pctRankChange": 10.8,
        "rank": 1
      }
    ]
  },
  "success": true
}
```

- `result` (`radar-get-ranking-top-domains.response.200.result`; object, required)
  - `meta` (`radar-get-ranking-top-domains.response.200.result.meta`; object, required)
    - `confidenceInfo` (`radar-get-ranking-top-domains.response.200.result.meta.confidenceInfo`; object, required, nullable)
      - `annotations` (`radar-get-ranking-top-domains.response.200.result.meta.confidenceInfo.annotations`; array of object, required)
        - `dataSource` (`radar-get-ranking-top-domains.response.200.result.meta.confidenceInfo.annotations.dataSource`; string, required) — Data source for annotations.
          - one of `"ALL"`, `"AI_BOTS"`, `"AI_GATEWAY"`, `"BGP"`, `"BOTS"`, `"CONNECTION_ANOMALY"`, `"CT"`, `"DNS"`, `"DNS_MAGNITUDE"`, `"DNS_AS112"`, `"DOS"`, `"EMAIL_ROUTING"`, `"EMAIL_SECURITY"`, `"FW"`, `"FW_PG"`, `"HTTP"`, `"HTTP_CONTROL"`, `"HTTP_CRAWLER_REFERER"`, `"HTTP_ORIGINS"`, `"IQI"`, `"LEAKED_CREDENTIALS"`, `"NET"`, `"ROBOTS_TXT"`, `"SPEED"`, `"WORKERS_AI"`
        - `description` (`radar-get-ranking-top-domains.response.200.result.meta.confidenceInfo.annotations.description`; string, required)
          - example: `"Cable cut in Tonga"`
        - `endDate` (`radar-get-ranking-top-domains.response.200.result.meta.confidenceInfo.annotations.endDate`; string, required)
          - format: `date-time`
        - `eventType` (`radar-get-ranking-top-domains.response.200.result.meta.confidenceInfo.annotations.eventType`; string, required) — Event type for annotations.
          - one of `"GENERAL"`, `"OUTAGE"`, `"PARTIAL_PROJECTION"`, `"PIPELINE"`, `"TRAFFIC_ANOMALY"`
        - `isInstantaneous` (`radar-get-ranking-top-domains.response.200.result.meta.confidenceInfo.annotations.isInstantaneous`; boolean, required) — Whether event is a single point in time or a time range.
        - `linkedUrl` (`radar-get-ranking-top-domains.response.200.result.meta.confidenceInfo.annotations.linkedUrl`; string, required)
          - format: `uri`
        - `startDate` (`radar-get-ranking-top-domains.response.200.result.meta.confidenceInfo.annotations.startDate`; string, required)
          - format: `date-time`
        - `tags` (`radar-get-ranking-top-domains.response.200.result.meta.confidenceInfo.annotations.tags`; array of string, optional)
      - `level` (`radar-get-ranking-top-domains.response.200.result.meta.confidenceInfo.level`; integer, required) — Provides an indication of how much confidence Cloudflare has in the data.
    - `dateRange` (`radar-get-ranking-top-domains.response.200.result.meta.dateRange`; array of object, required)
      - `endTime` (`radar-get-ranking-top-domains.response.200.result.meta.dateRange.endTime`; string, required) — Adjusted end of date range.
        - format: `date-time` · example: `"2022-09-17T10:22:57.555Z"`
      - `startTime` (`radar-get-ranking-top-domains.response.200.result.meta.dateRange.startTime`; string, required) — Adjusted start of date range.
        - format: `date-time` · example: `"2022-09-16T10:22:57.555Z"`
    - `lastUpdated` (`radar-get-ranking-top-domains.response.200.result.meta.lastUpdated`; string, required) — Timestamp of the last dataset update.
      - format: `date-time`
    - `normalization` (`radar-get-ranking-top-domains.response.200.result.meta.normalization`; string, required) — Normalization method applied to the results. Refer to [Normalization methods](https://developers.cloudflare.com/radar/concepts/normalization/).
      - one of `"PERCENTAGE"`, `"MIN0_MAX"`, `"MIN_MAX"`, `"RAW_VALUES"`, `"PERCENTAGE_CHANGE"`, `"ROLLING_AVERAGE"`, `"OVERLAPPED_PERCENTAGE"`, `"RATIO"`
    - `top_0` (`radar-get-ranking-top-domains.response.200.result.meta.top_0`; object, required)
      - `date` (`radar-get-ranking-top-domains.response.200.result.meta.top_0.date`; string, required)
        - format: `date`
    - `units` (`radar-get-ranking-top-domains.response.200.result.meta.units`; array of object, required) — Measurement units for the results.
      - `name` (`radar-get-ranking-top-domains.response.200.result.meta.units.name`; string, required)
        - example: `"*"`
      - `value` (`radar-get-ranking-top-domains.response.200.result.meta.units.value`; string, required)
        - example: `"requests"`
  - `top_0` (`radar-get-ranking-top-domains.response.200.result.top_0`; array of object, required)
    - `categories` (`radar-get-ranking-top-domains.response.200.result.top_0.categories`; array of object, required)
      - `id` (`radar-get-ranking-top-domains.response.200.result.top_0.categories.id`; integer, required)
        - example: `81`
      - `name` (`radar-get-ranking-top-domains.response.200.result.top_0.categories.name`; string, required)
        - example: `"Content Servers"`
      - `superCategoryId` (`radar-get-ranking-top-domains.response.200.result.top_0.categories.superCategoryId`; integer, required)
        - example: `26`
    - `domain` (`radar-get-ranking-top-domains.response.200.result.top_0.domain`; string, required)
      - example: `"google.com"`
    - `rank` (`radar-get-ranking-top-domains.response.200.result.top_0.rank`; integer, required)
      - example: `1`
    - `pctRankChange` (`radar-get-ranking-top-domains.response.200.result.top_0.pctRankChange`; number, optional) — Only available in TRENDING rankings.
      - example: `10.8`
- `success` (`radar-get-ranking-top-domains.response.200.success`; boolean, required)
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

- `errors` (`radar-get-ranking-top-domains.response.400.errors`; array of object, required)
  - `message` (`radar-get-ranking-top-domains.response.400.errors.message`; string, required)
- `result` (`radar-get-ranking-top-domains.response.400.result`; object, required)
- `success` (`radar-get-ranking-top-domains.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/ranking/methods/top/index.md
