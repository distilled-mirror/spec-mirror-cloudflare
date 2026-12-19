---
title: "Get speed tests summary"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get speed tests summary

Path: API Reference › Radar › Quality › Speed

`GET /radar/quality/speed/summary`

URL: `https://api.cloudflare.com/client/v4/radar/quality/speed/summary`

Retrieves a summary of bandwidth, latency, jitter, and packet loss, from the previous 90 days of Cloudflare Speed Test data.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `name` (`radar-get-quality-speed-summary.query.name`; array of string, optional) — Array of names used to label the series in the response.
- `dateEnd` (`radar-get-quality-speed-summary.query.dateEnd`; array of string, optional) — End of the date range (inclusive). Alternative to `dateRange`; provide together with `dateStart`. When requesting comparison series, every series must resolve to the same duration as the main series. Each `dateStart`/`dateEnd` is floored to the nearest 15 minutes before evaluation, so windows whose durations match only before alignment may be rejected.
  - example: `"2023-09-01T11:41:33.782Z"`
- `asn` (`radar-get-quality-speed-summary.query.asn`; array of string, optional) — Filters results by Autonomous System. Specify one or more Autonomous System Numbers (ASNs) as a comma-separated list. Prefix with `-` to exclude ASNs from results. For example, `-174, 3356` excludes results from AS174, but includes results from AS3356.
  - example: `"15169"`
- `location` (`radar-get-quality-speed-summary.query.location`; array of string, optional) — Filters results by location. Specify a comma-separated list of alpha-2 codes. Prefix with `-` to exclude locations from results. For example, `-US,PT` excludes results from the US, but includes results from PT.
  - example: `"US,CA"`
- `continent` (`radar-get-quality-speed-summary.query.continent`; array of string, optional) — Filters results by continent. Specify a comma-separated list of alpha-2 codes. Prefix with `-` to exclude continents from results. For example, `-EU,NA` excludes results from EU, but includes results from NA.
  - example: `"EU,NA"`
- `format` (`radar-get-quality-speed-summary.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar quality speed summary
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/quality/speed/summary \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.radar.quality.speed.summary();

console.log(response.meta);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.radar.quality.speed.summary()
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
  response, err := client.Radar.Quality.Speed.Summary(context.TODO(), radar.QualitySpeedSummaryParams{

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
    "summary_0": {
      "bandwidthDownload": "83.765201",
      "bandwidthUpload": "39.005561",
      "jitterIdle": "25.648713",
      "jitterLoaded": "77.462155",
      "latencyIdle": "83.165385",
      "latencyLoaded": "270.561124",
      "packetLoss": "1.23705"
    }
  },
  "success": true
}
```

- `result` (`radar-get-quality-speed-summary.response.200.result`; object, required)
  - `meta` (`radar-get-quality-speed-summary.response.200.result.meta`; object, required) — Metadata for the results.
    - `confidenceInfo` (`radar-get-quality-speed-summary.response.200.result.meta.confidenceInfo`; object, required)
      - `annotations` (`radar-get-quality-speed-summary.response.200.result.meta.confidenceInfo.annotations`; array of object, required)
        - `dataSource` (`radar-get-quality-speed-summary.response.200.result.meta.confidenceInfo.annotations.dataSource`; string, required) — Data source for annotations.
          - one of `"ALL"`, `"AI_BOTS"`, `"AI_GATEWAY"`, `"BGP"`, `"BOTS"`, `"CONNECTION_ANOMALY"`, `"CT"`, `"DNS"`, `"DNS_MAGNITUDE"`, `"DNS_AS112"`, `"DOS"`, `"EMAIL_ROUTING"`, `"EMAIL_SECURITY"`, `"FW"`, `"FW_PG"`, `"HTTP"`, `"HTTP_CONTROL"`, `"HTTP_CRAWLER_REFERER"`, `"HTTP_ORIGINS"`, `"IQI"`, `"LEAKED_CREDENTIALS"`, `"NET"`, `"ROBOTS_TXT"`, `"SPEED"`, `"WORKERS_AI"`
        - `description` (`radar-get-quality-speed-summary.response.200.result.meta.confidenceInfo.annotations.description`; string, required)
          - example: `"Cable cut in Tonga"`
        - `endDate` (`radar-get-quality-speed-summary.response.200.result.meta.confidenceInfo.annotations.endDate`; string, required)
          - format: `date-time`
        - `eventType` (`radar-get-quality-speed-summary.response.200.result.meta.confidenceInfo.annotations.eventType`; string, required) — Event type for annotations.
          - one of `"GENERAL"`, `"OUTAGE"`, `"PARTIAL_PROJECTION"`, `"PIPELINE"`, `"TRAFFIC_ANOMALY"`
        - `isInstantaneous` (`radar-get-quality-speed-summary.response.200.result.meta.confidenceInfo.annotations.isInstantaneous`; boolean, required) — Whether event is a single point in time or a time range.
        - `linkedUrl` (`radar-get-quality-speed-summary.response.200.result.meta.confidenceInfo.annotations.linkedUrl`; string, required)
          - format: `uri`
        - `startDate` (`radar-get-quality-speed-summary.response.200.result.meta.confidenceInfo.annotations.startDate`; string, required)
          - format: `date-time`
        - `tags` (`radar-get-quality-speed-summary.response.200.result.meta.confidenceInfo.annotations.tags`; array of string, optional)
      - `level` (`radar-get-quality-speed-summary.response.200.result.meta.confidenceInfo.level`; integer, required) — Provides an indication of how much confidence Cloudflare has in the data.
    - `dateRange` (`radar-get-quality-speed-summary.response.200.result.meta.dateRange`; array of object, required)
      - `endTime` (`radar-get-quality-speed-summary.response.200.result.meta.dateRange.endTime`; string, required) — Adjusted end of date range.
        - format: `date-time` · example: `"2022-09-17T10:22:57.555Z"`
      - `startTime` (`radar-get-quality-speed-summary.response.200.result.meta.dateRange.startTime`; string, required) — Adjusted start of date range.
        - format: `date-time` · example: `"2022-09-16T10:22:57.555Z"`
    - `lastUpdated` (`radar-get-quality-speed-summary.response.200.result.meta.lastUpdated`; string, required) — Timestamp of the last dataset update.
      - format: `date-time`
    - `normalization` (`radar-get-quality-speed-summary.response.200.result.meta.normalization`; string, required) — Normalization method applied to the results. Refer to [Normalization methods](https://developers.cloudflare.com/radar/concepts/normalization/).
      - one of `"PERCENTAGE"`, `"MIN0_MAX"`, `"MIN_MAX"`, `"RAW_VALUES"`, `"PERCENTAGE_CHANGE"`, `"ROLLING_AVERAGE"`, `"OVERLAPPED_PERCENTAGE"`, `"RATIO"`
    - `units` (`radar-get-quality-speed-summary.response.200.result.meta.units`; array of object, required) — Measurement units for the results.
      - `name` (`radar-get-quality-speed-summary.response.200.result.meta.units.name`; string, required)
        - example: `"*"`
      - `value` (`radar-get-quality-speed-summary.response.200.result.meta.units.value`; string, required)
        - example: `"requests"`
  - `summary_0` (`radar-get-quality-speed-summary.response.200.result.summary_0`; object, required)
    - `bandwidthDownload` (`radar-get-quality-speed-summary.response.200.result.summary_0.bandwidthDownload`; string, required) — A numeric string.
      - pattern: `^-?\d+(\.\d+)?$` · example: `"83.765201"`
    - `bandwidthUpload` (`radar-get-quality-speed-summary.response.200.result.summary_0.bandwidthUpload`; string, required) — A numeric string.
      - pattern: `^-?\d+(\.\d+)?$` · example: `"39.005561"`
    - `jitterIdle` (`radar-get-quality-speed-summary.response.200.result.summary_0.jitterIdle`; string, required) — A numeric string.
      - pattern: `^-?\d+(\.\d+)?$` · example: `"25.648713"`
    - `jitterLoaded` (`radar-get-quality-speed-summary.response.200.result.summary_0.jitterLoaded`; string, required) — A numeric string.
      - pattern: `^-?\d+(\.\d+)?$` · example: `"77.462155"`
    - `latencyIdle` (`radar-get-quality-speed-summary.response.200.result.summary_0.latencyIdle`; string, required) — A numeric string.
      - pattern: `^-?\d+(\.\d+)?$` · example: `"83.165385"`
    - `latencyLoaded` (`radar-get-quality-speed-summary.response.200.result.summary_0.latencyLoaded`; string, required) — A numeric string.
      - pattern: `^-?\d+(\.\d+)?$` · example: `"270.561124"`
    - `packetLoss` (`radar-get-quality-speed-summary.response.200.result.summary_0.packetLoss`; string, required) — A numeric string.
      - pattern: `^-?\d+(\.\d+)?$` · example: `"1.23705"`
- `success` (`radar-get-quality-speed-summary.response.200.success`; boolean, required)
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

- `errors` (`radar-get-quality-speed-summary.response.400.errors`; array of object, required)
  - `message` (`radar-get-quality-speed-summary.response.400.errors.message`; string, required)
- `result` (`radar-get-quality-speed-summary.response.400.result`; object, required)
- `success` (`radar-get-quality-speed-summary.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/quality/speed/methods/summary/index.md
