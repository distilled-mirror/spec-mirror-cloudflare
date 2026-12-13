---
title: "Get analytics by time"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get analytics by time

Path: API Reference › Spectrum › Analytics › Events › Bytimes

`GET /zones/{zone_id}/spectrum/analytics/events/bytime`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/spectrum/analytics/events/bytime`

Retrieves a list of aggregate metrics grouped by time interval.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Analytics Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`spectrum-analytics-(-by-time)-get-analytics-by-time.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `time_delta` (`spectrum-analytics-(-by-time)-get-analytics-by-time.query.time_delta`; string, required) — Used to select time series resolution.
  - one of `"year"`, `"quarter"`, `"month"`, `"week"`, `"day"`, `"hour"`, `"dekaminute"`, `"minute"` · example: `"minute"`
- `dimensions` (`spectrum-analytics-(-by-time)-get-analytics-by-time.query.dimensions`; array of string, optional) — Can be used to break down the data by given attributes. Options are: Dimension | Name | Example --------------------------|---------------------------------|-------------------------- event | Connection Event | connect, progress, disconnect, originError, clientFiltered appID | Application ID | 40d67c87c6cd4b889a4fd57805225e85 coloName | Colo Name | SFO ipVersion | IP version used by the client | 4, 6.
  - example: `["event","appID"]`
- `sort` (`spectrum-analytics-(-by-time)-get-analytics-by-time.query.sort`; array of string, optional) — The sort order for the result set; sort fields must be included in `metrics` or `dimensions`.
  - example: `["+count","-bytesIngress"]`
- `until` (`spectrum-analytics-(-by-time)-get-analytics-by-time.query.until`; string, optional) — End of time interval to query, defaults to current time. Timestamp must be in RFC3339 format and uses UTC unless otherwise specified.
  - format: `date-time`
- `metrics` (`spectrum-analytics-(-by-time)-get-analytics-by-time.query.metrics`; array of string, optional) — One or more metrics to compute. Options are: Metric | Name | Example | Unit --------------------------|-------------------------------------|--------------------------|-------------------------- count | Count of total events | 1000 | Count bytesIngress | Sum of ingress bytes | 1000 | Sum bytesEgress | Sum of egress bytes | 1000 | Sum durationAvg | Average connection duration | 1.0 | Time in milliseconds durationMedian | Median connection duration | 1.0 | Time in milliseconds duration90th | 90th percentile connection duration | 1.0 | Time in milliseconds duration99th | 99th percentile connection duration | 1.0 | Time in milliseconds.
  - example: `["count","bytesIngress"]`
- `filters` (`spectrum-analytics-(-by-time)-get-analytics-by-time.query.filters`; string, optional) — Used to filter rows by one or more dimensions. Filters can be combined using OR and AND boolean logic. AND takes precedence over OR in all the expressions. The OR operator is defined using a comma (,) or OR keyword surrounded by whitespace. The AND operator is defined using a semicolon (;) or AND keyword surrounded by whitespace. Note that the semicolon is a reserved character in URLs (rfc1738) and needs to be percent-encoded as %3B. Comparison options are: Operator | Name | URL Encoded --------------------------|---------------------------------|-------------------------- == | Equals | %3D%3D != | Does not equals | !%3D \> | Greater Than | %3E \< | Less Than | %3C \>= | Greater than or equal to | %3E%3D \<= | Less than or equal to | %3C%3D Use the above to construct filters.
  - example: `"event==disconnect%20AND%20coloName!=SFO"`
- `since` (`spectrum-analytics-(-by-time)-get-analytics-by-time.query.since`; string, optional) — Start of time interval to query, defaults to `until` - 6 hours. Timestamp must be in RFC3339 format and uses UTC unless otherwise specified.
  - format: `date-time`

## Code samples

### cf CLI

```cf
cf spectrum analytics events bytimes get \
    --time-delta <time-delta>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/spectrum/analytics/events/bytime \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "time_delta=$TIME_DELTA"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const bytime = await client.spectrum.analytics.events.bytimes.get({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  time_delta: 'minute',
});

console.log(bytime.data);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
bytime = client.spectrum.analytics.events.bytimes.get(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    time_delta="minute",
)
print(bytime.data)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/spectrum"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  bytime, err := client.Spectrum.Analytics.Events.Bytimes.Get(context.TODO(), spectrum.AnalyticsEventBytimeGetParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    TimeDelta: cloudflare.F(spectrum.AnalyticsEventBytimeGetParamsTimeDeltaMinute),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", bytime.Data)
}

```

## Responses

### 200

Get analytics by time response.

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
          "string"
        ],
        "metrics": [
          0
        ]
      }
    ],
    "data_lag": 3,
    "max": {
      "bytesEgress": 100,
      "bytesIngress": 50
    },
    "min": {
      "bytesEgress": 100,
      "bytesIngress": 50
    },
    "query": {
      "dimensions": [
        "event",
        "appID"
      ],
      "filters": "event==disconnect%20AND%20coloName!=SFO",
      "limit": 0,
      "metrics": [
        "count",
        "bytesIngress"
      ],
      "since": "2014-01-01T05:20:00.12345Z",
      "sort": [
        "+count",
        "-bytesIngress"
      ],
      "until": "2014-01-01T05:20:00.12345Z"
    },
    "rows": 5,
    "time_intervals": [
      [
        "2014-01-01T05:20:00.12345Z"
      ]
    ],
    "totals": {
      "bytesEgress": 100,
      "bytesIngress": 50
    }
  }
}
```

- `errors` (`spectrum-analytics-(-by-time)-get-analytics-by-time.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`spectrum-analytics-(-by-time)-get-analytics-by-time.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`spectrum-analytics-(-by-time)-get-analytics-by-time.response.200.errors.message`; string, required)
  - `documentation_url` (`spectrum-analytics-(-by-time)-get-analytics-by-time.response.200.errors.documentation_url`; string, optional)
  - `source` (`spectrum-analytics-(-by-time)-get-analytics-by-time.response.200.errors.source`; object, optional)
    - `pointer` (`spectrum-analytics-(-by-time)-get-analytics-by-time.response.200.errors.source.pointer`; string, optional)
- `messages` (`spectrum-analytics-(-by-time)-get-analytics-by-time.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`spectrum-analytics-(-by-time)-get-analytics-by-time.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`spectrum-analytics-(-by-time)-get-analytics-by-time.response.200.messages.message`; string, required)
  - `documentation_url` (`spectrum-analytics-(-by-time)-get-analytics-by-time.response.200.messages.documentation_url`; string, optional)
  - `source` (`spectrum-analytics-(-by-time)-get-analytics-by-time.response.200.messages.source`; object, optional)
    - `pointer` (`spectrum-analytics-(-by-time)-get-analytics-by-time.response.200.messages.source.pointer`; string, optional)
- `success` (`spectrum-analytics-(-by-time)-get-analytics-by-time.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`spectrum-analytics-(-by-time)-get-analytics-by-time.response.200.result`; object, optional)
  - `data` (`spectrum-analytics-(-by-time)-get-analytics-by-time.response.200.result.data`; array of object, required) — List of columns returned by the analytics query.
    - `dimensions` (`spectrum-analytics-(-by-time)-get-analytics-by-time.response.200.result.data.dimensions`; array of string, optional)
    - `metrics` (`spectrum-analytics-(-by-time)-get-analytics-by-time.response.200.result.data.metrics`; one of, optional)
      - one of the following: `array<number>`, `array<array<number>>`
  - `data_lag` (`spectrum-analytics-(-by-time)-get-analytics-by-time.response.200.result.data_lag`; number, required) — Number of seconds between current time and last processed event, i.e. how many seconds of data could be missing.
    - minimum: `0` · example: `3`
  - `max` (`spectrum-analytics-(-by-time)-get-analytics-by-time.response.200.result.max`; map of number, required) — Maximum result for each selected metrics across all data.
    - example: `{"bytesEgress":100,"bytesIngress":50}`
  - `min` (`spectrum-analytics-(-by-time)-get-analytics-by-time.response.200.result.min`; map of number, required) — Minimum result for each selected metrics across all data.
    - example: `{"bytesEgress":100,"bytesIngress":50}`
  - `query` (`spectrum-analytics-(-by-time)-get-analytics-by-time.response.200.result.query`; object, required)
    - `dimensions` (`spectrum-analytics-(-by-time)-get-analytics-by-time.response.200.result.query.dimensions`; array of string, optional) — Can be used to break down the data by given attributes. Options are: Dimension | Name | Example --------------------------|---------------------------------|-------------------------- event | Connection Event | connect, progress, disconnect, originError, clientFiltered appID | Application ID | 40d67c87c6cd4b889a4fd57805225e85 coloName | Colo Name | SFO ipVersion | IP version used by the client | 4, 6.
      - one of `"event"`, `"appID"`, `"coloName"`, `"ipVersion"` · example: `["event","appID"]`
    - `filters` (`spectrum-analytics-(-by-time)-get-analytics-by-time.response.200.result.query.filters`; string, optional) — Used to filter rows by one or more dimensions. Filters can be combined using OR and AND boolean logic. AND takes precedence over OR in all the expressions. The OR operator is defined using a comma (,) or OR keyword surrounded by whitespace. The AND operator is defined using a semicolon (;) or AND keyword surrounded by whitespace. Note that the semicolon is a reserved character in URLs (rfc1738) and needs to be percent-encoded as %3B. Comparison options are: Operator | Name | URL Encoded --------------------------|---------------------------------|-------------------------- == | Equals | %3D%3D != | Does not equals | !%3D \> | Greater Than | %3E \< | Less Than | %3C \>= | Greater than or equal to | %3E%3D \<= | Less than or equal to | %3C%3D Use the above to construct filters.
      - example: `"event==disconnect%20AND%20coloName!=SFO"`
    - `limit` (`spectrum-analytics-(-by-time)-get-analytics-by-time.response.200.result.query.limit`; number, optional) — Limit number of returned metrics.
    - `metrics` (`spectrum-analytics-(-by-time)-get-analytics-by-time.response.200.result.query.metrics`; array of string, optional) — One or more metrics to compute. Options are: Metric | Name | Example | Unit --------------------------|-------------------------------------|--------------------------|-------------------------- count | Count of total events | 1000 | Count bytesIngress | Sum of ingress bytes | 1000 | Sum bytesEgress | Sum of egress bytes | 1000 | Sum durationAvg | Average connection duration | 1.0 | Time in milliseconds durationMedian | Median connection duration | 1.0 | Time in milliseconds duration90th | 90th percentile connection duration | 1.0 | Time in milliseconds duration99th | 99th percentile connection duration | 1.0 | Time in milliseconds.
      - one of `"count"`, `"bytesIngress"`, `"bytesEgress"`, `"durationAvg"`, `"durationMedian"`, `"duration90th"`, `"duration99th"` · example: `["count","bytesIngress"]`
    - `since` (`spectrum-analytics-(-by-time)-get-analytics-by-time.response.200.result.query.since`; string, optional) — Start of time interval to query, defaults to `until` - 6 hours. Timestamp must be in RFC3339 format and uses UTC unless otherwise specified.
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `sort` (`spectrum-analytics-(-by-time)-get-analytics-by-time.response.200.result.query.sort`; array of string, optional) — The sort order for the result set; sort fields must be included in `metrics` or `dimensions`.
      - example: `["+count","-bytesIngress"]`
    - `until` (`spectrum-analytics-(-by-time)-get-analytics-by-time.response.200.result.query.until`; string, optional) — End of time interval to query, defaults to current time. Timestamp must be in RFC3339 format and uses UTC unless otherwise specified.
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `rows` (`spectrum-analytics-(-by-time)-get-analytics-by-time.response.200.result.rows`; number, required) — Total number of rows in the result.
    - minimum: `0` · example: `5`
  - `totals` (`spectrum-analytics-(-by-time)-get-analytics-by-time.response.200.result.totals`; map of number, required) — Total result for each selected metrics across all data.
    - example: `{"bytesEgress":100,"bytesIngress":50}`
  - `time_intervals` (`spectrum-analytics-(-by-time)-get-analytics-by-time.response.200.result.time_intervals`; array of array\<string\>, optional) — List of time interval buckets: [start, end].

### 4XX

Get analytics by time response failure.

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

- `errors` (`spectrum-analytics-(-by-time)-get-analytics-by-time.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`spectrum-analytics-(-by-time)-get-analytics-by-time.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`spectrum-analytics-(-by-time)-get-analytics-by-time.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`spectrum-analytics-(-by-time)-get-analytics-by-time.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/spectrum/analytics/events/bytimes/methods/get/index.md
