---
title: "Get time series distribution of AI bots HTTP requests by dimension."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get time series distribution of AI bots HTTP requests by dimension.

Path: API Reference › Radar › AI › Bots

`GET /radar/ai/bots/timeseries_groups/{dimension}`

URL: `https://api.cloudflare.com/client/v4/radar/ai/bots/timeseries_groups/{dimension}`

Retrieves the distribution of HTTP requests from AI bots, grouped by the specified dimension over time.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `dimension` (`radar-get-ai-bots-timeseries-group.path.dimension`; string, required) — Specifies the attribute by which to group the results.
  - one of `"USER_AGENT"`, `"CRAWL_PURPOSE"`, `"INDUSTRY"`, `"VERTICAL"`, `"CONTENT_TYPE"`, `"RESPONSE_STATUS"`, `"RESPONSE_STATUS_CATEGORY"`

## Query parameters

- `aggInterval` (`radar-get-ai-bots-timeseries-group.query.aggInterval`; string, optional) — Aggregation interval of the results (e.g., in 15 minutes or 1 hour intervals). Refer to [Aggregation intervals](https://developers.cloudflare.com/radar/concepts/aggregation-intervals/). When omitted, the interval is auto-selected from the requested date range; finer intervals are only available for shorter ranges. If the requested interval is too granular for the date range, the request is rejected.
  - one of `"15m"`, `"1h"`, `"1d"`, `"1w"` · example: `"1h"`
- `name` (`radar-get-ai-bots-timeseries-group.query.name`; array of string, optional) — Array of names used to label the series in the response.
- `dateRange` (`radar-get-ai-bots-timeseries-group.query.dateRange`; array of string, optional) — Filters results by relative date range ending at the current time, with each value producing a separate series. Use `<n>d` for days (up to `364d`) or `<n>w` for weeks (up to `52w`). Append `control` to request the equivalent previous period for comparison: the comparison window is shifted back by the current window's length rounded up to a whole number of weeks, so it keeps the same weekday alignment and does not overlap the current window (e.g. `7dcontrol` covers days -14 to -7, `10dcontrol` covers days -24 to -14). For example, pass `7d` and `7dcontrol` to compare this week with the previous week. All series must resolve to the same duration as the main series; relative ranges (including `control`) satisfy this automatically. Use this parameter or set specific start and end dates (`dateStart` and `dateEnd` parameters).
  - example: `"7d"`
- `dateStart` (`radar-get-ai-bots-timeseries-group.query.dateStart`; array of string, optional) — Start of the date range. Alternative to `dateRange`; provide together with `dateEnd`. When requesting comparison series, every series must resolve to the same duration as the main series. Each `dateStart`/`dateEnd` is floored to the nearest 15 minutes before evaluation, so windows whose durations match only before alignment may be rejected.
  - example: `"2023-09-01T11:41:33.782Z"`
- `dateEnd` (`radar-get-ai-bots-timeseries-group.query.dateEnd`; array of string, optional) — End of the date range (inclusive). Alternative to `dateRange`; provide together with `dateStart`. When requesting comparison series, every series must resolve to the same duration as the main series. Each `dateStart`/`dateEnd` is floored to the nearest 15 minutes before evaluation, so windows whose durations match only before alignment may be rejected.
  - example: `"2023-09-01T11:41:33.782Z"`
- `asn` (`radar-get-ai-bots-timeseries-group.query.asn`; array of string, optional) — Filters results by Autonomous System. Specify one or more Autonomous System Numbers (ASNs) as a comma-separated list. Prefix with `-` to exclude ASNs from results. For example, `-174, 3356` excludes results from AS174, but includes results from AS3356.
  - example: `"15169"`
- `location` (`radar-get-ai-bots-timeseries-group.query.location`; array of string, optional) — Filters results by location. Specify a comma-separated list of alpha-2 codes. Prefix with `-` to exclude locations from results. For example, `-US,PT` excludes results from the US, but includes results from PT.
  - example: `"US,CA"`
- `continent` (`radar-get-ai-bots-timeseries-group.query.continent`; array of string, optional) — Filters results by continent. Specify a comma-separated list of alpha-2 codes. Prefix with `-` to exclude continents from results. For example, `-EU,NA` excludes results from EU, but includes results from NA.
  - example: `"EU,NA"`
- `crawlPurpose` (`radar-get-ai-bots-timeseries-group.query.crawlPurpose`; array of string, optional) — Filters results by bot crawl purpose.
- `userAgent` (`radar-get-ai-bots-timeseries-group.query.userAgent`; array of string, optional) — Filters results by user agent.
- `industry` (`radar-get-ai-bots-timeseries-group.query.industry`; array of string, optional) — Filters results by industry.
- `vertical` (`radar-get-ai-bots-timeseries-group.query.vertical`; array of string, optional) — Filters results by vertical.
- `contentType` (`radar-get-ai-bots-timeseries-group.query.contentType`; array of string, optional) — Filters results by content type category. When set, results can only be further filtered by location, continent, or Autonomous System.
- `responseStatus` (`radar-get-ai-bots-timeseries-group.query.responseStatus`; array of string, optional) — Filters results by HTTP response status code (e.g. 200, 403, 404). Only [IANA-registered codes](https://www.iana.org/assignments/http-status-codes/http-status-codes.xhtml) are accepted.
- `responseStatusCategory` (`radar-get-ai-bots-timeseries-group.query.responseStatusCategory`; array of string, optional) — Filters results by HTTP response status code category.
- `limitPerGroup` (`radar-get-ai-bots-timeseries-group.query.limitPerGroup`; integer, optional) — Limits the number of objects per group to the top items within the specified time range. When item count exceeds the limit, extra items appear grouped under an "other" category. Only supported on high-cardinality dimensions; otherwise the request is rejected. Minimum value is 2.
  - example: `10`
- `normalization` (`radar-get-ai-bots-timeseries-group.query.normalization`; string, optional) — Normalization method applied to the results. Refer to [Normalization methods](https://developers.cloudflare.com/radar/concepts/normalization/). `PERCENTAGE_CHANGE` requires exactly one comparison series (e.g. a `control` date range).
  - one of `"PERCENTAGE"`, `"MIN0_MAX"`, `"PERCENTAGE_CHANGE"` · default: `"PERCENTAGE"` · example: `"PERCENTAGE"`
- `format` (`radar-get-ai-bots-timeseries-group.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar ai bots timeseries-groups <dimension>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/ai/bots/timeseries_groups/$DIMENSION \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.radar.ai.bots.timeseriesGroups('USER_AGENT');

console.log(response.meta);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.radar.ai.bots.timeseries_groups(
    dimension="USER_AGENT",
)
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
  response, err := client.Radar.AI.Bots.TimeseriesGroups(
    context.TODO(),
    radar.AIBotTimeseriesGroupsParamsDimensionUserAgent,
    radar.AIBotTimeseriesGroupsParams{

    },
  )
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
      "aggInterval": "FIFTEEN_MINUTES",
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
    "serie_0": {
      "facebookexternalhit": [
        "0.862022"
      ],
      "timestamps": [
        "2024-07-30T03:00:00Z"
      ]
    }
  },
  "success": true
}
```

- `result` (`radar-get-ai-bots-timeseries-group.response.200.result`; object, required)
  - `meta` (`radar-get-ai-bots-timeseries-group.response.200.result.meta`; object, required) — Metadata for the results.
    - `aggInterval` (`radar-get-ai-bots-timeseries-group.response.200.result.meta.aggInterval`; string, required) — Aggregation interval of the results (e.g., in 15 minutes or 1 hour intervals). Refer to [Aggregation intervals](https://developers.cloudflare.com/radar/concepts/aggregation-intervals/).
      - one of `"FIFTEEN_MINUTES"`, `"ONE_HOUR"`, `"ONE_DAY"`, `"ONE_WEEK"`, `"ONE_MONTH"`
    - `confidenceInfo` (`radar-get-ai-bots-timeseries-group.response.200.result.meta.confidenceInfo`; object, required)
      - `annotations` (`radar-get-ai-bots-timeseries-group.response.200.result.meta.confidenceInfo.annotations`; array of object, required)
        - `dataSource` (`radar-get-ai-bots-timeseries-group.response.200.result.meta.confidenceInfo.annotations.dataSource`; string, required) — Data source for annotations.
          - one of `"ALL"`, `"AI_BOTS"`, `"AI_GATEWAY"`, `"BGP"`, `"BOTS"`, `"CONNECTION_ANOMALY"`, `"CT"`, `"DNS"`, `"DNS_MAGNITUDE"`, `"DNS_AS112"`, `"DOS"`, `"EMAIL_ROUTING"`, `"EMAIL_SECURITY"`, `"FW"`, `"FW_PG"`, `"HTTP"`, `"HTTP_CONTROL"`, `"HTTP_CRAWLER_REFERER"`, `"HTTP_ORIGINS"`, `"IQI"`, `"LEAKED_CREDENTIALS"`, `"NET"`, `"ROBOTS_TXT"`, `"SPEED"`, `"WORKERS_AI"`
        - `description` (`radar-get-ai-bots-timeseries-group.response.200.result.meta.confidenceInfo.annotations.description`; string, required)
          - example: `"Cable cut in Tonga"`
        - `endDate` (`radar-get-ai-bots-timeseries-group.response.200.result.meta.confidenceInfo.annotations.endDate`; string, required)
          - format: `date-time`
        - `eventType` (`radar-get-ai-bots-timeseries-group.response.200.result.meta.confidenceInfo.annotations.eventType`; string, required) — Event type for annotations.
          - one of `"GENERAL"`, `"OUTAGE"`, `"PARTIAL_PROJECTION"`, `"PIPELINE"`, `"TRAFFIC_ANOMALY"`
        - `isInstantaneous` (`radar-get-ai-bots-timeseries-group.response.200.result.meta.confidenceInfo.annotations.isInstantaneous`; boolean, required) — Whether event is a single point in time or a time range.
        - `linkedUrl` (`radar-get-ai-bots-timeseries-group.response.200.result.meta.confidenceInfo.annotations.linkedUrl`; string, required)
          - format: `uri`
        - `startDate` (`radar-get-ai-bots-timeseries-group.response.200.result.meta.confidenceInfo.annotations.startDate`; string, required)
          - format: `date-time`
        - `tags` (`radar-get-ai-bots-timeseries-group.response.200.result.meta.confidenceInfo.annotations.tags`; array of string, optional)
      - `level` (`radar-get-ai-bots-timeseries-group.response.200.result.meta.confidenceInfo.level`; integer, required) — Provides an indication of how much confidence Cloudflare has in the data.
    - `dateRange` (`radar-get-ai-bots-timeseries-group.response.200.result.meta.dateRange`; array of object, required)
      - `endTime` (`radar-get-ai-bots-timeseries-group.response.200.result.meta.dateRange.endTime`; string, required) — Adjusted end of date range.
        - format: `date-time` · example: `"2022-09-17T10:22:57.555Z"`
      - `startTime` (`radar-get-ai-bots-timeseries-group.response.200.result.meta.dateRange.startTime`; string, required) — Adjusted start of date range.
        - format: `date-time` · example: `"2022-09-16T10:22:57.555Z"`
    - `lastUpdated` (`radar-get-ai-bots-timeseries-group.response.200.result.meta.lastUpdated`; string, required) — Timestamp of the last dataset update.
      - format: `date-time`
    - `normalization` (`radar-get-ai-bots-timeseries-group.response.200.result.meta.normalization`; string, required) — Normalization method applied to the results. Refer to [Normalization methods](https://developers.cloudflare.com/radar/concepts/normalization/).
      - one of `"PERCENTAGE"`, `"MIN0_MAX"`, `"MIN_MAX"`, `"RAW_VALUES"`, `"PERCENTAGE_CHANGE"`, `"ROLLING_AVERAGE"`, `"OVERLAPPED_PERCENTAGE"`, `"RATIO"`
    - `units` (`radar-get-ai-bots-timeseries-group.response.200.result.meta.units`; array of object, required) — Measurement units for the results.
      - `name` (`radar-get-ai-bots-timeseries-group.response.200.result.meta.units.name`; string, required)
        - example: `"*"`
      - `value` (`radar-get-ai-bots-timeseries-group.response.200.result.meta.units.value`; string, required)
        - example: `"requests"`
  - `serie_0` (`radar-get-ai-bots-timeseries-group.response.200.result.serie_0`; object, required)
    - example: `{"facebookexternalhit":["0.862022"],"timestamps":["2024-07-30T03:00:00Z"]}`
    - `timestamps` (`radar-get-ai-bots-timeseries-group.response.200.result.serie_0.timestamps`; array of string, required)
      - format: `date-time`
- `success` (`radar-get-ai-bots-timeseries-group.response.200.success`; boolean, required)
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

- `errors` (`radar-get-ai-bots-timeseries-group.response.400.errors`; array of object, required)
  - `message` (`radar-get-ai-bots-timeseries-group.response.400.errors.message`; string, required)
- `result` (`radar-get-ai-bots-timeseries-group.response.400.result`; object, required)
- `success` (`radar-get-ai-bots-timeseries-group.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/ai/bots/methods/timeseries-groups/index.md
