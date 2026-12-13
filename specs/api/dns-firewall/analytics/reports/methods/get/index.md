---
title: "Table"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Table

> **Deprecated.**

Path: API Reference › DNS Firewall › Analytics › Reports

`GET /accounts/{account_id}/dns_firewall/{dns_firewall_id}/dns_analytics/report`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dns_firewall/{dns_firewall_id}/dns_analytics/report`

Retrieves a list of summarised aggregate metrics over a given time period.

See [Analytics API properties](https://developers.cloudflare.com/dns/reference/analytics-api-properties/) for detailed information about the available query parameters.

Accepted token permissions (at least one required): `DNS Firewall Write`, `DNS Firewall Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `dns_firewall_id` (`dns-firewall-analytics-table.path.dns_firewall_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `account_id` (`dns-firewall-analytics-table.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `metrics` (`dns-firewall-analytics-table.query.metrics`; string, optional) — A comma-separated list of metrics to query.
  - example: `"queryCount,uncachedCount"`
- `dimensions` (`dns-firewall-analytics-table.query.dimensions`; string, optional) — A comma-separated list of dimensions to group results by.
  - example: `"queryType"`
- `since` (`dns-firewall-analytics-table.query.since`; string, optional) — Start date and time of requesting data period in ISO 8601 format.
  - format: `date-time` · example: `"2023-11-11T12:00:00Z"`
- `until` (`dns-firewall-analytics-table.query.until`; string, optional) — End date and time of requesting data period in ISO 8601 format.
  - format: `date-time` · example: `"2023-11-11T13:00:00Z"`
- `limit` (`dns-firewall-analytics-table.query.limit`; integer, optional) — Limit number of returned metrics.
  - default: `100000` · example: `100`
- `sort` (`dns-firewall-analytics-table.query.sort`; string, optional) — A comma-separated list of dimensions to sort by, where each dimension may be prefixed by - (descending) or + (ascending).
  - example: `"+responseCode,-queryName"`
- `filters` (`dns-firewall-analytics-table.query.filters`; string, optional) — Segmentation filter in 'attribute operator value' format.
  - example: `"responseCode==NOERROR,queryType==A"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dns_firewall/$DNS_FIREWALL_ID/dns_analytics/report \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const report = await client.dnsFirewall.analytics.reports.get('023e105f4ecef8ad9ca31a8372d0c353', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(report.data);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
report = client.dns_firewall.analytics.reports.get(
    dns_firewall_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(report.data)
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
  report, err := client.DNSFirewall.Analytics.Reports.Get(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    dns_firewall.AnalyticsReportGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", report.Data)
}

```

## Responses

### 200

Table response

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
          0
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
      "until": "2023-11-11T13:00:00Z"
    },
    "rows": 100,
    "totals": {}
  }
}
```

- `errors` (`dns-firewall-analytics-table.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dns-firewall-analytics-table.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dns-firewall-analytics-table.response.200.errors.message`; string, required)
  - `documentation_url` (`dns-firewall-analytics-table.response.200.errors.documentation_url`; string, optional)
  - `source` (`dns-firewall-analytics-table.response.200.errors.source`; object, optional)
    - `pointer` (`dns-firewall-analytics-table.response.200.errors.source.pointer`; string, optional)
- `messages` (`dns-firewall-analytics-table.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dns-firewall-analytics-table.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dns-firewall-analytics-table.response.200.messages.message`; string, required)
  - `documentation_url` (`dns-firewall-analytics-table.response.200.messages.documentation_url`; string, optional)
  - `source` (`dns-firewall-analytics-table.response.200.messages.source`; object, optional)
    - `pointer` (`dns-firewall-analytics-table.response.200.messages.source.pointer`; string, optional)
- `success` (`dns-firewall-analytics-table.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dns-firewall-analytics-table.response.200.result`; object, optional)
  - `data` (`dns-firewall-analytics-table.response.200.result.data`; array of object, required)
    - `metrics` (`dns-firewall-analytics-table.response.200.result.data.metrics`; array of number, required) — Array with one item per requested metric. Each item is a single value.
  - `data_lag` (`dns-firewall-analytics-table.response.200.result.data_lag`; number, required) — Number of seconds between current time and last processed event, in another words how many seconds of data could be missing.
    - minimum: `0` · example: `60`
  - `max` (`dns-firewall-analytics-table.response.200.result.max`; object, required) — Maximum results for each metric (object mapping metric names to values). Currently always an empty object.
  - `min` (`dns-firewall-analytics-table.response.200.result.min`; object, required) — Minimum results for each metric (object mapping metric names to values). Currently always an empty object.
  - `query` (`dns-firewall-analytics-table.response.200.result.query`; object, required)
    - `dimensions` (`dns-firewall-analytics-table.response.200.result.query.dimensions`; array of string, required) — Array of dimension names.
      - example: `["responseCode","queryName"]`
    - `limit` (`dns-firewall-analytics-table.response.200.result.query.limit`; integer, required) — Limit number of returned metrics.
      - default: `100000` · example: `100`
    - `metrics` (`dns-firewall-analytics-table.response.200.result.query.metrics`; array of string, required) — Array of metric names.
      - example: `["queryCount","responseTimeAvg"]`
    - `since` (`dns-firewall-analytics-table.response.200.result.query.since`; string, required) — Start date and time of requesting data period in ISO 8601 format.
      - format: `date-time` · example: `"2023-11-11T12:00:00Z"`
    - `until` (`dns-firewall-analytics-table.response.200.result.query.until`; string, required) — End date and time of requesting data period in ISO 8601 format.
      - format: `date-time` · example: `"2023-11-11T13:00:00Z"`
    - `filters` (`dns-firewall-analytics-table.response.200.result.query.filters`; string, optional) — Segmentation filter in 'attribute operator value' format.
      - example: `"responseCode==NOERROR,queryType==A"`
    - `sort` (`dns-firewall-analytics-table.response.200.result.query.sort`; array of string, optional) — Array of dimensions to sort by, where each dimension may be prefixed by - (descending) or + (ascending).
      - example: `["+responseCode","-queryName"]`
  - `rows` (`dns-firewall-analytics-table.response.200.result.rows`; number, required) — Total number of rows in the result.
    - minimum: `0` · example: `100`
  - `totals` (`dns-firewall-analytics-table.response.200.result.totals`; object, required) — Total results for metrics across all data (object mapping metric names to values).

### 4XX

Table response failure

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
          0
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
      "until": "2023-11-11T13:00:00Z"
    },
    "rows": 100,
    "totals": {}
  },
  "success": false
}
```

- `errors` (`dns-firewall-analytics-table.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dns-firewall-analytics-table.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dns-firewall-analytics-table.response.4XX.result`; object, required)
  - `data` (`dns-firewall-analytics-table.response.4XX.result.data`; array of object, required)
    - `metrics` (`dns-firewall-analytics-table.response.4XX.result.data.metrics`; array of number, required) — Array with one item per requested metric. Each item is a single value.
  - `data_lag` (`dns-firewall-analytics-table.response.4XX.result.data_lag`; number, required) — Number of seconds between current time and last processed event, in another words how many seconds of data could be missing.
    - minimum: `0` · example: `60`
  - `max` (`dns-firewall-analytics-table.response.4XX.result.max`; object, required) — Maximum results for each metric (object mapping metric names to values). Currently always an empty object.
  - `min` (`dns-firewall-analytics-table.response.4XX.result.min`; object, required) — Minimum results for each metric (object mapping metric names to values). Currently always an empty object.
  - `query` (`dns-firewall-analytics-table.response.4XX.result.query`; object, required)
    - `dimensions` (`dns-firewall-analytics-table.response.4XX.result.query.dimensions`; array of string, required) — Array of dimension names.
      - example: `["responseCode","queryName"]`
    - `limit` (`dns-firewall-analytics-table.response.4XX.result.query.limit`; integer, required) — Limit number of returned metrics.
      - default: `100000` · example: `100`
    - `metrics` (`dns-firewall-analytics-table.response.4XX.result.query.metrics`; array of string, required) — Array of metric names.
      - example: `["queryCount","responseTimeAvg"]`
    - `since` (`dns-firewall-analytics-table.response.4XX.result.query.since`; string, required) — Start date and time of requesting data period in ISO 8601 format.
      - format: `date-time` · example: `"2023-11-11T12:00:00Z"`
    - `until` (`dns-firewall-analytics-table.response.4XX.result.query.until`; string, required) — End date and time of requesting data period in ISO 8601 format.
      - format: `date-time` · example: `"2023-11-11T13:00:00Z"`
    - `filters` (`dns-firewall-analytics-table.response.4XX.result.query.filters`; string, optional) — Segmentation filter in 'attribute operator value' format.
      - example: `"responseCode==NOERROR,queryType==A"`
    - `sort` (`dns-firewall-analytics-table.response.4XX.result.query.sort`; array of string, optional) — Array of dimensions to sort by, where each dimension may be prefixed by - (descending) or + (ascending).
      - example: `["+responseCode","-queryName"]`
  - `rows` (`dns-firewall-analytics-table.response.4XX.result.rows`; number, required) — Total number of rows in the result.
    - minimum: `0` · example: `100`
  - `totals` (`dns-firewall-analytics-table.response.4XX.result.totals`; object, required) — Total results for metrics across all data (object mapping metric names to values).
- `success` (`dns-firewall-analytics-table.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/dns-firewall/analytics/reports/methods/get/index.md
