---
title: "Get top domain categories by robots.txt files parsed"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get top domain categories by robots.txt files parsed

Path: API Reference › Radar › Robots TXT › Top

`GET /radar/robots_txt/top/domain_categories`

URL: `https://api.cloudflare.com/client/v4/radar/robots_txt/top/domain_categories`

Retrieves the top domain categories by the number of robots.txt files parsed.

Accepted token permissions (at least one required): `User Details Write`, `User Details Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Query parameters

- `limit` (`radar-get-robots-txt-top-domain-categories-by-files-parsed.query.limit`; integer, optional) — Limits the number of objects returned in the response.
  - minimum: `0` · default: `5` · example: `5`
- `name` (`radar-get-robots-txt-top-domain-categories-by-files-parsed.query.name`; array of string, optional) — Array of names used to label the series in the response.
- `userAgentCategory` (`radar-get-robots-txt-top-domain-categories-by-files-parsed.query.userAgentCategory`; string, optional) — Filters results by user agent category.
  - one of `"AI"` · default: `"AI"` · example: `"AI"`
- `date` (`radar-get-robots-txt-top-domain-categories-by-files-parsed.query.date`; array of string, optional) — Filters results by the specified array of dates.
  - example: `"2022-09-19T00:00:00Z"`
- `format` (`radar-get-robots-txt-top-domain-categories-by-files-parsed.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"json"`

## Code samples

### cf CLI

```cf
cf radar robots-txt top domain-categories
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/robots_txt/top/domain_categories \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.radar.robotsTXT.top.domainCategories();

console.log(response.meta);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.radar.robots_txt.top.domain_categories()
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
  response, err := client.Radar.RobotsTXT.Top.DomainCategories(context.TODO(), radar.RobotsTXTTopDomainCategoriesParams{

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
      "units": [
        {
          "name": "*",
          "value": "requests"
        }
      ]
    },
    "top_0": [
      {
        "name": "News & Media",
        "value": 273
      }
    ]
  },
  "success": true
}
```

- `result` (`radar-get-robots-txt-top-domain-categories-by-files-parsed.response.200.result`; object, required)
  - `meta` (`radar-get-robots-txt-top-domain-categories-by-files-parsed.response.200.result.meta`; object, required) — Metadata for the results.
    - `confidenceInfo` (`radar-get-robots-txt-top-domain-categories-by-files-parsed.response.200.result.meta.confidenceInfo`; object, required, nullable)
      - `annotations` (`radar-get-robots-txt-top-domain-categories-by-files-parsed.response.200.result.meta.confidenceInfo.annotations`; array of object, required)
        - `dataSource` (`radar-get-robots-txt-top-domain-categories-by-files-parsed.response.200.result.meta.confidenceInfo.annotations.dataSource`; string, required) — Data source for annotations.
          - one of `"ALL"`, `"AI_BOTS"`, `"AI_GATEWAY"`, `"BGP"`, `"BOTS"`, `"CONNECTION_ANOMALY"`, `"CT"`, `"DNS"`, `"DNS_MAGNITUDE"`, `"DNS_AS112"`, `"DOS"`, `"EMAIL_ROUTING"`, `"EMAIL_SECURITY"`, `"FW"`, `"FW_PG"`, `"HTTP"`, `"HTTP_CONTROL"`, `"HTTP_CRAWLER_REFERER"`, `"HTTP_ORIGINS"`, `"IQI"`, `"LEAKED_CREDENTIALS"`, `"NET"`, `"ROBOTS_TXT"`, `"SPEED"`, `"WORKERS_AI"`
        - `description` (`radar-get-robots-txt-top-domain-categories-by-files-parsed.response.200.result.meta.confidenceInfo.annotations.description`; string, required)
          - example: `"Cable cut in Tonga"`
        - `endDate` (`radar-get-robots-txt-top-domain-categories-by-files-parsed.response.200.result.meta.confidenceInfo.annotations.endDate`; string, required)
          - format: `date-time`
        - `eventType` (`radar-get-robots-txt-top-domain-categories-by-files-parsed.response.200.result.meta.confidenceInfo.annotations.eventType`; string, required) — Event type for annotations.
          - one of `"GENERAL"`, `"OUTAGE"`, `"PARTIAL_PROJECTION"`, `"PIPELINE"`, `"TRAFFIC_ANOMALY"`
        - `isInstantaneous` (`radar-get-robots-txt-top-domain-categories-by-files-parsed.response.200.result.meta.confidenceInfo.annotations.isInstantaneous`; boolean, required) — Whether event is a single point in time or a time range.
        - `linkedUrl` (`radar-get-robots-txt-top-domain-categories-by-files-parsed.response.200.result.meta.confidenceInfo.annotations.linkedUrl`; string, required)
          - format: `uri`
        - `startDate` (`radar-get-robots-txt-top-domain-categories-by-files-parsed.response.200.result.meta.confidenceInfo.annotations.startDate`; string, required)
          - format: `date-time`
        - `tags` (`radar-get-robots-txt-top-domain-categories-by-files-parsed.response.200.result.meta.confidenceInfo.annotations.tags`; array of string, optional)
      - `level` (`radar-get-robots-txt-top-domain-categories-by-files-parsed.response.200.result.meta.confidenceInfo.level`; integer, required) — Provides an indication of how much confidence Cloudflare has in the data.
    - `dateRange` (`radar-get-robots-txt-top-domain-categories-by-files-parsed.response.200.result.meta.dateRange`; array of object, required)
      - `endTime` (`radar-get-robots-txt-top-domain-categories-by-files-parsed.response.200.result.meta.dateRange.endTime`; string, required) — Adjusted end of date range.
        - format: `date-time` · example: `"2022-09-17T10:22:57.555Z"`
      - `startTime` (`radar-get-robots-txt-top-domain-categories-by-files-parsed.response.200.result.meta.dateRange.startTime`; string, required) — Adjusted start of date range.
        - format: `date-time` · example: `"2022-09-16T10:22:57.555Z"`
    - `lastUpdated` (`radar-get-robots-txt-top-domain-categories-by-files-parsed.response.200.result.meta.lastUpdated`; string, required) — Timestamp of the last dataset update.
      - format: `date-time`
    - `normalization` (`radar-get-robots-txt-top-domain-categories-by-files-parsed.response.200.result.meta.normalization`; string, required) — Normalization method applied to the results. Refer to [Normalization methods](https://developers.cloudflare.com/radar/concepts/normalization/).
      - one of `"PERCENTAGE"`, `"MIN0_MAX"`, `"MIN_MAX"`, `"RAW_VALUES"`, `"PERCENTAGE_CHANGE"`, `"ROLLING_AVERAGE"`, `"OVERLAPPED_PERCENTAGE"`, `"RATIO"`
    - `units` (`radar-get-robots-txt-top-domain-categories-by-files-parsed.response.200.result.meta.units`; array of object, required) — Measurement units for the results.
      - `name` (`radar-get-robots-txt-top-domain-categories-by-files-parsed.response.200.result.meta.units.name`; string, required)
        - example: `"*"`
      - `value` (`radar-get-robots-txt-top-domain-categories-by-files-parsed.response.200.result.meta.units.value`; string, required)
        - example: `"requests"`
  - `top_0` (`radar-get-robots-txt-top-domain-categories-by-files-parsed.response.200.result.top_0`; array of object, required)
    - `name` (`radar-get-robots-txt-top-domain-categories-by-files-parsed.response.200.result.top_0.name`; string, required)
      - example: `"News & Media"`
    - `value` (`radar-get-robots-txt-top-domain-categories-by-files-parsed.response.200.result.top_0.value`; integer, required)
      - example: `273`
- `success` (`radar-get-robots-txt-top-domain-categories-by-files-parsed.response.200.success`; boolean, required)
  - example: `true`

### 404

Not found.

#### Example

```json
{
  "error": "Not Found."
}
```

- `error` (`radar-get-robots-txt-top-domain-categories-by-files-parsed.response.404.error`; string, required)
  - example: `"Not Found."`


Source: https://docs.cf-api-docs.workers.dev/api/radar/robots-txt/top/methods/domain-categories/index.md
