---
title: "Get zones bandwidth report"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get zones bandwidth report

Path: API Reference › Spectrum › Analytics › Zones › Report

`GET /user/spectrum_analytics/zones/report`

URL: `https://api.cloudflare.com/client/v4/user/spectrum_analytics/zones/report`

Retrieves a list of total bandwidth by zone over a given time period.

Accepted token permissions (at least one required): `User Details Write`, `User Details Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `since` (`spectrum-analytics-get-zones-report.query.since`; string, optional) — Start of time interval to query, defaults to `until` - 6 hours. Timestamp must be in RFC3339 format and uses UTC unless otherwise specified.
  - format: `date-time`
- `until` (`spectrum-analytics-get-zones-report.query.until`; string, optional) — End of time interval to query, defaults to current time. Timestamp must be in RFC3339 format and uses UTC unless otherwise specified.
  - format: `date-time`
- `cdn_traffic` (`spectrum-analytics-get-zones-report.query.cdn_traffic`; boolean, optional) — Include CDN traffic in the bandwidth aggregation.
  - default: `true`

## Code samples

### cf CLI

```cf
cf spectrum analytics zones report get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/user/spectrum_analytics/zones/report \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const reports = await client.user.spectrumAnalytics.zones.reports.get();

console.log(reports);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
reports = client.user.spectrum_analytics.zones.reports.get()
print(reports)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/user"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  reports, err := client.User.SpectrumAnalytics.Zones.Reports.Get(context.TODO(), user.SpectrumAnalyticsZoneReportGetParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", reports)
}

```

## Responses

### 200

Get zones bandwidth report response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  },
  "query": {
    "since": "2014-01-01T05:20:00.12345Z",
    "until": "2014-01-01T05:20:00.12345Z"
  },
  "result": [
    {
      "totals": {
        "bandwidth": {
          "all": 0,
          "egress": 0,
          "ingress": 0
        }
      },
      "zone_id": "023e105f4ecef8ad9ca31a8372d0c353"
    }
  ]
}
```

- `errors` (`spectrum-analytics-get-zones-report.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`spectrum-analytics-get-zones-report.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`spectrum-analytics-get-zones-report.response.200.errors.message`; string, required)
  - `documentation_url` (`spectrum-analytics-get-zones-report.response.200.errors.documentation_url`; string, optional)
  - `source` (`spectrum-analytics-get-zones-report.response.200.errors.source`; object, optional)
    - `pointer` (`spectrum-analytics-get-zones-report.response.200.errors.source.pointer`; string, optional)
- `messages` (`spectrum-analytics-get-zones-report.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`spectrum-analytics-get-zones-report.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`spectrum-analytics-get-zones-report.response.200.messages.message`; string, required)
  - `documentation_url` (`spectrum-analytics-get-zones-report.response.200.messages.documentation_url`; string, optional)
  - `source` (`spectrum-analytics-get-zones-report.response.200.messages.source`; object, optional)
    - `pointer` (`spectrum-analytics-get-zones-report.response.200.messages.source.pointer`; string, optional)
- `success` (`spectrum-analytics-get-zones-report.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `query` (`spectrum-analytics-get-zones-report.response.200.query`; object, required)
  - `since` (`spectrum-analytics-get-zones-report.response.200.query.since`; string, required) — Start of time interval to query, defaults to `until` - 6 hours. Timestamp must be in RFC3339 format and uses UTC unless otherwise specified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `until` (`spectrum-analytics-get-zones-report.response.200.query.until`; string, required) — End of time interval to query, defaults to current time. Timestamp must be in RFC3339 format and uses UTC unless otherwise specified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
- `result` (`spectrum-analytics-get-zones-report.response.200.result`; array of object, required)
  - `totals` (`spectrum-analytics-get-zones-report.response.200.result.totals`; object, required)
    - `bandwidth` (`spectrum-analytics-get-zones-report.response.200.result.totals.bandwidth`; object, required)
      - `all` (`spectrum-analytics-get-zones-report.response.200.result.totals.bandwidth.all`; number, required) — Sum of ingress and egress bytes transferred.
      - `egress` (`spectrum-analytics-get-zones-report.response.200.result.totals.bandwidth.egress`; number, required) — Sum of egress bytes transferred.
      - `ingress` (`spectrum-analytics-get-zones-report.response.200.result.totals.bandwidth.ingress`; number, required) — Sum of ingress bytes transferred.
  - `zone_id` (`spectrum-analytics-get-zones-report.response.200.result.zone_id`; string, required) — Identifier.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `result_info` (`spectrum-analytics-get-zones-report.response.200.result_info`; object, optional)
  - `count` (`spectrum-analytics-get-zones-report.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`spectrum-analytics-get-zones-report.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`spectrum-analytics-get-zones-report.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`spectrum-analytics-get-zones-report.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`spectrum-analytics-get-zones-report.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`

### 4XX

Get zones bandwidth report response failure.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`spectrum-analytics-get-zones-report.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`spectrum-analytics-get-zones-report.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`spectrum-analytics-get-zones-report.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`spectrum-analytics-get-zones-report.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/spectrum/analytics/zones/report/methods/get/index.md
