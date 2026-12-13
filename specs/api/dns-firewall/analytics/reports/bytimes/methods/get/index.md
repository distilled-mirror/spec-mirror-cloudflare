---
title: "By Time"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# By Time

> **Deprecated.**

Path: API Reference › DNS Firewall › Analytics › Reports › Bytimes

`GET /accounts/{account_id}/dns_firewall/{dns_firewall_id}/dns_analytics/report/bytime`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dns_firewall/{dns_firewall_id}/dns_analytics/report/bytime`

Retrieves a list of aggregate metrics grouped by time interval.

See [Analytics API properties](https://developers.cloudflare.com/dns/reference/analytics-api-properties/) for detailed information about the available query parameters.

Accepted token permissions (at least one required): `DNS Firewall Write`, `DNS Firewall Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `dns_firewall_id` (`dns-firewall-analytics-by-time.path.dns_firewall_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `account_id` (`dns-firewall-analytics-by-time.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `metrics` (`dns-firewall-analytics-by-time.query.metrics`; string, optional) — A comma-separated list of metrics to query.
  - example: `"queryCount,uncachedCount"`
- `dimensions` (`dns-firewall-analytics-by-time.query.dimensions`; string, optional) — A comma-separated list of dimensions to group results by.
  - example: `"queryType"`
- `since` (`dns-firewall-analytics-by-time.query.since`; string, optional) — Start date and time of requesting data period in ISO 8601 format.
  - format: `date-time` · example: `"2023-11-11T12:00:00Z"`
- `until` (`dns-firewall-analytics-by-time.query.until`; string, optional) — End date and time of requesting data period in ISO 8601 format.
  - format: `date-time` · example: `"2023-11-11T13:00:00Z"`
- `limit` (`dns-firewall-analytics-by-time.query.limit`; integer, optional) — Limit number of returned metrics.
  - default: `100000` · example: `100`
- `sort` (`dns-firewall-analytics-by-time.query.sort`; string, optional) — A comma-separated list of dimensions to sort by, where each dimension may be prefixed by - (descending) or + (ascending).
  - example: `"+responseCode,-queryName"`
- `filters` (`dns-firewall-analytics-by-time.query.filters`; string, optional) — Segmentation filter in 'attribute operator value' format.
  - example: `"responseCode==NOERROR,queryType==A"`
- `time_delta` (`dns-firewall-analytics-by-time.query.time_delta`; string, optional) — Unit of time to group data by.
  - one of `"all"`, `"auto"`, `"year"`, `"quarter"`, `"month"`, `"week"`, `"day"`, `"hour"`, `"dekaminute"`, `"minute"` · example: `"hour"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dns_firewall/$DNS_FIREWALL_ID/dns_analytics/report/bytime \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const byTime = await client.dnsFirewall.analytics.reports.bytimes.get(
  '023e105f4ecef8ad9ca31a8372d0c353',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(byTime.data);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
by_time = client.dns_firewall.analytics.reports.bytimes.get(
    dns_firewall_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(by_time.data)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/dns_firewall"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  byTime, err := client.DNSFirewall.Analytics.Reports.Bytimes.Get(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    dns_firewall.AnalyticsReportBytimeGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", byTime.Data)
}

```

## Responses

### 200

By Time response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "data": [
      {
        "dimensions": [
          "NODATA"
        ],
        "metrics": [
          [
            0
          ]
        ]
      }
    ],
    "data_lag": 60,
    "max": {},
    "min": {},
    "query": {
      "dimensions": [
        "responseCode",
        "queryName"
      ],
      "filters": "responseCode==NOERROR,queryType==A",
      "limit": 100,
      "metrics": [
        "queryCount",
        "responseTimeAvg"
      ],
      "since": "2023-11-11T12:00:00Z",
      "sort": [
        "+responseCode",
        "-queryName"
      ],
      "until": "2023-11-11T13:00:00Z",
      "time_delta": "hour"
    },
    "rows": 100,
    "totals": {},
    "time_intervals": [
      [
        "2023-11-11T12:00:00Z"
      ]
    ]
  }
}
```

- `errors` (`dns-firewall-analytics-by-time.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dns-firewall-analytics-by-time.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dns-firewall-analytics-by-time.response.200.errors.message`; string, required)
  - `documentation_url` (`dns-firewall-analytics-by-time.response.200.errors.documentation_url`; string, optional)
  - `source` (`dns-firewall-analytics-by-time.response.200.errors.source`; object, optional)
    - `pointer` (`dns-firewall-analytics-by-time.response.200.errors.source.pointer`; string, optional)
- `messages` (`dns-firewall-analytics-by-time.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dns-firewall-analytics-by-time.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dns-firewall-analytics-by-time.response.200.messages.message`; string, required)
  - `documentation_url` (`dns-firewall-analytics-by-time.response.200.messages.documentation_url`; string, optional)
  - `source` (`dns-firewall-analytics-by-time.response.200.messages.source`; object, optional)
    - `pointer` (`dns-firewall-analytics-by-time.response.200.messages.source.pointer`; string, optional)
- `success` (`dns-firewall-analytics-by-time.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dns-firewall-analytics-by-time.response.200.result`; object, optional)
  - `data` (`dns-firewall-analytics-by-time.response.200.result.data`; array of object, required)
    - `metrics` (`dns-firewall-analytics-by-time.response.200.result.data.metrics`; array of array\<number\>, required) — Array with one item per requested metric. Each item is an array of values, broken down by time interval.
  - `data_lag` (`dns-firewall-analytics-by-time.response.200.result.data_lag`; number, required) — Number of seconds between current time and last processed event, in another words how many seconds of data could be missing.
    - minimum: `0` · example: `60`
  - `max` (`dns-firewall-analytics-by-time.response.200.result.max`; object, required) — Maximum results for each metric (object mapping metric names to values). Currently always an empty object.
  - `min` (`dns-firewall-analytics-by-time.response.200.result.min`; object, required) — Minimum results for each metric (object mapping metric names to values). Currently always an empty object.
  - `query` (`dns-firewall-analytics-by-time.response.200.result.query`; object, required)
    - `time_delta` (`dns-firewall-analytics-by-time.response.200.result.query.time_delta`; string, required) — Unit of time to group data by.
      - one of `"all"`, `"auto"`, `"year"`, `"quarter"`, `"month"`, `"week"`, `"day"`, `"hour"`, `"dekaminute"`, `"minute"` · example: `"hour"`
  - `rows` (`dns-firewall-analytics-by-time.response.200.result.rows`; number, required) — Total number of rows in the result.
    - minimum: `0` · example: `100`
  - `totals` (`dns-firewall-analytics-by-time.response.200.result.totals`; object, required) — Total results for metrics across all data (object mapping metric names to values).
  - `time_intervals` (`dns-firewall-analytics-by-time.response.200.result.time_intervals`; array of array\<string\>, required) — Array of time intervals in the response data. Each interval is represented as an array containing two values: the start time, and the end time.

### 4XX

By Time response failure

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
  "result": {
    "data": [
      {
        "dimensions": [
          "NODATA"
        ],
        "metrics": [
          [
            0
          ]
        ]
      }
    ],
    "data_lag": 60,
    "max": {},
    "min": {},
    "query": {
      "dimensions": [
        "responseCode",
        "queryName"
      ],
      "filters": "responseCode==NOERROR,queryType==A",
      "limit": 100,
      "metrics": [
        "queryCount",
        "responseTimeAvg"
      ],
      "since": "2023-11-11T12:00:00Z",
      "sort": [
        "+responseCode",
        "-queryName"
      ],
      "until": "2023-11-11T13:00:00Z",
      "time_delta": "hour"
    },
    "rows": 100,
    "totals": {},
    "time_intervals": [
      [
        "2023-11-11T12:00:00Z"
      ]
    ]
  },
  "success": false
}
```

- `errors` (`dns-firewall-analytics-by-time.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dns-firewall-analytics-by-time.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dns-firewall-analytics-by-time.response.4XX.result`; object, required)
  - `data` (`dns-firewall-analytics-by-time.response.4XX.result.data`; array of object, required)
    - `metrics` (`dns-firewall-analytics-by-time.response.4XX.result.data.metrics`; array of array\<number\>, required) — Array with one item per requested metric. Each item is an array of values, broken down by time interval.
  - `data_lag` (`dns-firewall-analytics-by-time.response.4XX.result.data_lag`; number, required) — Number of seconds between current time and last processed event, in another words how many seconds of data could be missing.
    - minimum: `0` · example: `60`
  - `max` (`dns-firewall-analytics-by-time.response.4XX.result.max`; object, required) — Maximum results for each metric (object mapping metric names to values). Currently always an empty object.
  - `min` (`dns-firewall-analytics-by-time.response.4XX.result.min`; object, required) — Minimum results for each metric (object mapping metric names to values). Currently always an empty object.
  - `query` (`dns-firewall-analytics-by-time.response.4XX.result.query`; object, required)
    - `time_delta` (`dns-firewall-analytics-by-time.response.4XX.result.query.time_delta`; string, required) — Unit of time to group data by.
      - one of `"all"`, `"auto"`, `"year"`, `"quarter"`, `"month"`, `"week"`, `"day"`, `"hour"`, `"dekaminute"`, `"minute"` · example: `"hour"`
  - `rows` (`dns-firewall-analytics-by-time.response.4XX.result.rows`; number, required) — Total number of rows in the result.
    - minimum: `0` · example: `100`
  - `totals` (`dns-firewall-analytics-by-time.response.4XX.result.totals`; object, required) — Total results for metrics across all data (object mapping metric names to values).
  - `time_intervals` (`dns-firewall-analytics-by-time.response.4XX.result.time_intervals`; array of array\<string\>, required) — Array of time intervals in the response data. Each interval is represented as an array containing two values: the start time, and the end time.
- `success` (`dns-firewall-analytics-by-time.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/dns-firewall/analytics/reports/bytimes/methods/get/index.md
