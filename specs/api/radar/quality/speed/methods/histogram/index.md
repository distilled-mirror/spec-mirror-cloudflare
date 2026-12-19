---
title: "Get speed tests histogram"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get speed tests histogram

Path: API Reference › Radar › Quality › Speed

`GET /radar/quality/speed/histogram`

URL: `https://api.cloudflare.com/client/v4/radar/quality/speed/histogram`

Retrieves a histogram from the previous 90 days of Cloudflare Speed Test data, split into fixed bandwidth (Mbps), latency (ms), or jitter (ms) buckets.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `name` (`radar-get-quality-speed-histogram.query.name`; array of string, optional) — Array of names used to label the series in the response.
- `dateEnd` (`radar-get-quality-speed-histogram.query.dateEnd`; array of string, optional) — End of the date range (inclusive). Alternative to `dateRange`; provide together with `dateStart`. When requesting comparison series, every series must resolve to the same duration as the main series. Each `dateStart`/`dateEnd` is floored to the nearest 15 minutes before evaluation, so windows whose durations match only before alignment may be rejected.
  - example: `"2023-09-01T11:41:33.782Z"`
- `asn` (`radar-get-quality-speed-histogram.query.asn`; array of string, optional) — Filters results by Autonomous System. Specify one or more Autonomous System Numbers (ASNs) as a comma-separated list. Prefix with `-` to exclude ASNs from results. For example, `-174, 3356` excludes results from AS174, but includes results from AS3356.
  - example: `"15169"`
- `location` (`radar-get-quality-speed-histogram.query.location`; array of string, optional) — Filters results by location. Specify a comma-separated list of alpha-2 codes. Prefix with `-` to exclude locations from results. For example, `-US,PT` excludes results from the US, but includes results from PT.
  - example: `"US,CA"`
- `continent` (`radar-get-quality-speed-histogram.query.continent`; array of string, optional) — Filters results by continent. Specify a comma-separated list of alpha-2 codes. Prefix with `-` to exclude continents from results. For example, `-EU,NA` excludes results from EU, but includes results from NA.
  - example: `"EU,NA"`
- `bucketSize` (`radar-get-quality-speed-histogram.query.bucketSize`; integer, optional) — Specifies the width for every bucket in the histogram.
- `metricGroup` (`radar-get-quality-speed-histogram.query.metricGroup`; string, optional) — Metrics to be returned.
  - one of `"BANDWIDTH"`, `"LATENCY"`, `"JITTER"` · default: `"BANDWIDTH"` · example: `"BANDWIDTH"`
- `format` (`radar-get-quality-speed-histogram.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar quality speed histogram
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/quality/speed/histogram \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.radar.quality.speed.histogram();

console.log(response.histogram_0);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.radar.quality.speed.histogram()
print(response.histogram_0)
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
  response, err := client.Radar.Quality.Speed.Histogram(context.TODO(), radar.QualitySpeedHistogramParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Histogram0)
}

```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "histogram_0": {
      "bandwidthDownload": [
        "83681"
      ],
      "bandwidthUpload": [
        "181079"
      ],
      "bucketMin": [
        "0"
      ]
    },
    "meta": {
      "bucketSize": 0,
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
      "totalTests": [
        0
      ],
      "units": [
        {
          "name": "*",
          "value": "requests"
        }
      ]
    }
  },
  "success": true
}
```

- `result` (`radar-get-quality-speed-histogram.response.200.result`; object, required)
  - `histogram_0` (`radar-get-quality-speed-histogram.response.200.result.histogram_0`; object, required)
    - `bandwidthDownload` (`radar-get-quality-speed-histogram.response.200.result.histogram_0.bandwidthDownload`; array of string, required)
      - pattern: `^-?\d+(\.\d+)?$`
    - `bandwidthUpload` (`radar-get-quality-speed-histogram.response.200.result.histogram_0.bandwidthUpload`; array of string, required)
      - pattern: `^-?\d+(\.\d+)?$`
    - `bucketMin` (`radar-get-quality-speed-histogram.response.200.result.histogram_0.bucketMin`; array of string, required)
      - pattern: `^-?\d+(\.\d+)?$`
  - `meta` (`radar-get-quality-speed-histogram.response.200.result.meta`; object, required) — Metadata for the results.
    - `bucketSize` (`radar-get-quality-speed-histogram.response.200.result.meta.bucketSize`; integer, required) — The width for every bucket in the histogram.
    - `confidenceInfo` (`radar-get-quality-speed-histogram.response.200.result.meta.confidenceInfo`; object, required)
      - `annotations` (`radar-get-quality-speed-histogram.response.200.result.meta.confidenceInfo.annotations`; array of object, required)
        - `dataSource` (`radar-get-quality-speed-histogram.response.200.result.meta.confidenceInfo.annotations.dataSource`; string, required) — Data source for annotations.
          - one of `"ALL"`, `"AI_BOTS"`, `"AI_GATEWAY"`, `"BGP"`, `"BOTS"`, `"CONNECTION_ANOMALY"`, `"CT"`, `"DNS"`, `"DNS_MAGNITUDE"`, `"DNS_AS112"`, `"DOS"`, `"EMAIL_ROUTING"`, `"EMAIL_SECURITY"`, `"FW"`, `"FW_PG"`, `"HTTP"`, `"HTTP_CONTROL"`, `"HTTP_CRAWLER_REFERER"`, `"HTTP_ORIGINS"`, `"IQI"`, `"LEAKED_CREDENTIALS"`, `"NET"`, `"ROBOTS_TXT"`, `"SPEED"`, `"WORKERS_AI"`
        - `description` (`radar-get-quality-speed-histogram.response.200.result.meta.confidenceInfo.annotations.description`; string, required)
          - example: `"Cable cut in Tonga"`
        - `endDate` (`radar-get-quality-speed-histogram.response.200.result.meta.confidenceInfo.annotations.endDate`; string, required)
          - format: `date-time`
        - `eventType` (`radar-get-quality-speed-histogram.response.200.result.meta.confidenceInfo.annotations.eventType`; string, required) — Event type for annotations.
          - one of `"GENERAL"`, `"OUTAGE"`, `"PARTIAL_PROJECTION"`, `"PIPELINE"`, `"TRAFFIC_ANOMALY"`
        - `isInstantaneous` (`radar-get-quality-speed-histogram.response.200.result.meta.confidenceInfo.annotations.isInstantaneous`; boolean, required) — Whether event is a single point in time or a time range.
        - `linkedUrl` (`radar-get-quality-speed-histogram.response.200.result.meta.confidenceInfo.annotations.linkedUrl`; string, required)
          - format: `uri`
        - `startDate` (`radar-get-quality-speed-histogram.response.200.result.meta.confidenceInfo.annotations.startDate`; string, required)
          - format: `date-time`
        - `tags` (`radar-get-quality-speed-histogram.response.200.result.meta.confidenceInfo.annotations.tags`; array of string, optional)
      - `level` (`radar-get-quality-speed-histogram.response.200.result.meta.confidenceInfo.level`; integer, required) — Provides an indication of how much confidence Cloudflare has in the data.
    - `dateRange` (`radar-get-quality-speed-histogram.response.200.result.meta.dateRange`; array of object, required)
      - `endTime` (`radar-get-quality-speed-histogram.response.200.result.meta.dateRange.endTime`; string, required) — Adjusted end of date range.
        - format: `date-time` · example: `"2022-09-17T10:22:57.555Z"`
      - `startTime` (`radar-get-quality-speed-histogram.response.200.result.meta.dateRange.startTime`; string, required) — Adjusted start of date range.
        - format: `date-time` · example: `"2022-09-16T10:22:57.555Z"`
    - `lastUpdated` (`radar-get-quality-speed-histogram.response.200.result.meta.lastUpdated`; string, required) — Timestamp of the last dataset update.
      - format: `date-time`
    - `normalization` (`radar-get-quality-speed-histogram.response.200.result.meta.normalization`; string, required) — Normalization method applied to the results. Refer to [Normalization methods](https://developers.cloudflare.com/radar/concepts/normalization/).
      - one of `"PERCENTAGE"`, `"MIN0_MAX"`, `"MIN_MAX"`, `"RAW_VALUES"`, `"PERCENTAGE_CHANGE"`, `"ROLLING_AVERAGE"`, `"OVERLAPPED_PERCENTAGE"`, `"RATIO"`
    - `totalTests` (`radar-get-quality-speed-histogram.response.200.result.meta.totalTests`; array of integer, required)
    - `units` (`radar-get-quality-speed-histogram.response.200.result.meta.units`; array of object, required) — Measurement units for the results.
      - `name` (`radar-get-quality-speed-histogram.response.200.result.meta.units.name`; string, required)
        - example: `"*"`
      - `value` (`radar-get-quality-speed-histogram.response.200.result.meta.units.value`; string, required)
        - example: `"requests"`
- `success` (`radar-get-quality-speed-histogram.response.200.success`; boolean, required)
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

- `errors` (`radar-get-quality-speed-histogram.response.400.errors`; array of object, required)
  - `message` (`radar-get-quality-speed-histogram.response.400.errors.message`; string, required)
- `result` (`radar-get-quality-speed-histogram.response.400.result`; object, required)
- `success` (`radar-get-quality-speed-histogram.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/quality/speed/methods/histogram/index.md
