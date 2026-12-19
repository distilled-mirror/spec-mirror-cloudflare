---
title: "Get top locations by speed test results"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get top locations by speed test results

Path: API Reference › Radar › Quality › Speed › Top

`GET /radar/quality/speed/top/locations`

URL: `https://api.cloudflare.com/client/v4/radar/quality/speed/top/locations`

Retrieves the top locations by bandwidth, latency, jitter, or packet loss, from the previous 90 days of Cloudflare Speed Test data.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `limit` (`radar-get-quality-speed-top-locations.query.limit`; integer, optional) — Limits the number of objects returned in the response.
  - minimum: `0` · default: `5` · example: `5`
- `name` (`radar-get-quality-speed-top-locations.query.name`; array of string, optional) — Array of names used to label the series in the response.
- `dateEnd` (`radar-get-quality-speed-top-locations.query.dateEnd`; array of string, optional) — End of the date range (inclusive). Alternative to `dateRange`; provide together with `dateStart`. When requesting comparison series, every series must resolve to the same duration as the main series. Each `dateStart`/`dateEnd` is floored to the nearest 15 minutes before evaluation, so windows whose durations match only before alignment may be rejected.
  - example: `"2023-09-01T11:41:33.782Z"`
- `asn` (`radar-get-quality-speed-top-locations.query.asn`; array of string, optional) — Filters results by Autonomous System. Specify one or more Autonomous System Numbers (ASNs) as a comma-separated list. Prefix with `-` to exclude ASNs from results. For example, `-174, 3356` excludes results from AS174, but includes results from AS3356.
  - example: `"15169"`
- `location` (`radar-get-quality-speed-top-locations.query.location`; array of string, optional) — Filters results by location. Specify a comma-separated list of alpha-2 codes. Prefix with `-` to exclude locations from results. For example, `-US,PT` excludes results from the US, but includes results from PT.
  - example: `"US,CA"`
- `continent` (`radar-get-quality-speed-top-locations.query.continent`; array of string, optional) — Filters results by continent. Specify a comma-separated list of alpha-2 codes. Prefix with `-` to exclude continents from results. For example, `-EU,NA` excludes results from EU, but includes results from NA.
  - example: `"EU,NA"`
- `orderBy` (`radar-get-quality-speed-top-locations.query.orderBy`; string, optional) — Specifies the metric to order the results by.
  - one of `"BANDWIDTH_DOWNLOAD"`, `"BANDWIDTH_UPLOAD"`, `"LATENCY_IDLE"`, `"LATENCY_LOADED"`, `"JITTER_IDLE"`, `"JITTER_LOADED"` · default: `"BANDWIDTH_DOWNLOAD"`
- `reverse` (`radar-get-quality-speed-top-locations.query.reverse`; boolean, optional) — Reverses the order of results.
- `format` (`radar-get-quality-speed-top-locations.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar quality speed top locations
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/quality/speed/top/locations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.radar.quality.speed.top.locations();

console.log(response.meta);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.radar.quality.speed.top.locations()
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
  response, err := client.Radar.Quality.Speed.Top.Locations(context.TODO(), radar.QualitySpeedTopLocationsParams{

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
        "bandwidthDownload": "295.886073",
        "bandwidthUpload": "158.85269",
        "clientCountryAlpha2": "IS",
        "clientCountryName": "Iceland",
        "jitterIdle": "9.640685",
        "jitterLoaded": "46.480023",
        "latencyIdle": "15.208124",
        "latencyLoaded": "114.758887",
        "numTests": 13123,
        "rankPower": 0.77
      }
    ]
  },
  "success": true
}
```

- `result` (`radar-get-quality-speed-top-locations.response.200.result`; object, required)
  - `meta` (`radar-get-quality-speed-top-locations.response.200.result.meta`; object, required) — Metadata for the results.
    - `confidenceInfo` (`radar-get-quality-speed-top-locations.response.200.result.meta.confidenceInfo`; object, required, nullable)
      - `annotations` (`radar-get-quality-speed-top-locations.response.200.result.meta.confidenceInfo.annotations`; array of object, required)
        - `dataSource` (`radar-get-quality-speed-top-locations.response.200.result.meta.confidenceInfo.annotations.dataSource`; string, required) — Data source for annotations.
          - one of `"ALL"`, `"AI_BOTS"`, `"AI_GATEWAY"`, `"BGP"`, `"BOTS"`, `"CONNECTION_ANOMALY"`, `"CT"`, `"DNS"`, `"DNS_MAGNITUDE"`, `"DNS_AS112"`, `"DOS"`, `"EMAIL_ROUTING"`, `"EMAIL_SECURITY"`, `"FW"`, `"FW_PG"`, `"HTTP"`, `"HTTP_CONTROL"`, `"HTTP_CRAWLER_REFERER"`, `"HTTP_ORIGINS"`, `"IQI"`, `"LEAKED_CREDENTIALS"`, `"NET"`, `"ROBOTS_TXT"`, `"SPEED"`, `"WORKERS_AI"`
        - `description` (`radar-get-quality-speed-top-locations.response.200.result.meta.confidenceInfo.annotations.description`; string, required)
          - example: `"Cable cut in Tonga"`
        - `endDate` (`radar-get-quality-speed-top-locations.response.200.result.meta.confidenceInfo.annotations.endDate`; string, required)
          - format: `date-time`
        - `eventType` (`radar-get-quality-speed-top-locations.response.200.result.meta.confidenceInfo.annotations.eventType`; string, required) — Event type for annotations.
          - one of `"GENERAL"`, `"OUTAGE"`, `"PARTIAL_PROJECTION"`, `"PIPELINE"`, `"TRAFFIC_ANOMALY"`
        - `isInstantaneous` (`radar-get-quality-speed-top-locations.response.200.result.meta.confidenceInfo.annotations.isInstantaneous`; boolean, required) — Whether event is a single point in time or a time range.
        - `linkedUrl` (`radar-get-quality-speed-top-locations.response.200.result.meta.confidenceInfo.annotations.linkedUrl`; string, required)
          - format: `uri`
        - `startDate` (`radar-get-quality-speed-top-locations.response.200.result.meta.confidenceInfo.annotations.startDate`; string, required)
          - format: `date-time`
        - `tags` (`radar-get-quality-speed-top-locations.response.200.result.meta.confidenceInfo.annotations.tags`; array of string, optional)
      - `level` (`radar-get-quality-speed-top-locations.response.200.result.meta.confidenceInfo.level`; integer, required) — Provides an indication of how much confidence Cloudflare has in the data.
    - `dateRange` (`radar-get-quality-speed-top-locations.response.200.result.meta.dateRange`; array of object, required)
      - `endTime` (`radar-get-quality-speed-top-locations.response.200.result.meta.dateRange.endTime`; string, required) — Adjusted end of date range.
        - format: `date-time` · example: `"2022-09-17T10:22:57.555Z"`
      - `startTime` (`radar-get-quality-speed-top-locations.response.200.result.meta.dateRange.startTime`; string, required) — Adjusted start of date range.
        - format: `date-time` · example: `"2022-09-16T10:22:57.555Z"`
    - `lastUpdated` (`radar-get-quality-speed-top-locations.response.200.result.meta.lastUpdated`; string, required) — Timestamp of the last dataset update.
      - format: `date-time`
    - `normalization` (`radar-get-quality-speed-top-locations.response.200.result.meta.normalization`; string, required) — Normalization method applied to the results. Refer to [Normalization methods](https://developers.cloudflare.com/radar/concepts/normalization/).
      - one of `"PERCENTAGE"`, `"MIN0_MAX"`, `"MIN_MAX"`, `"RAW_VALUES"`, `"PERCENTAGE_CHANGE"`, `"ROLLING_AVERAGE"`, `"OVERLAPPED_PERCENTAGE"`, `"RATIO"`
    - `units` (`radar-get-quality-speed-top-locations.response.200.result.meta.units`; array of object, required) — Measurement units for the results.
      - `name` (`radar-get-quality-speed-top-locations.response.200.result.meta.units.name`; string, required)
        - example: `"*"`
      - `value` (`radar-get-quality-speed-top-locations.response.200.result.meta.units.value`; string, required)
        - example: `"requests"`
  - `top_0` (`radar-get-quality-speed-top-locations.response.200.result.top_0`; array of object, required)
    - `bandwidthDownload` (`radar-get-quality-speed-top-locations.response.200.result.top_0.bandwidthDownload`; string, required) — A numeric string.
      - pattern: `^-?\d+(\.\d+)?$` · example: `"295.886073"`
    - `bandwidthUpload` (`radar-get-quality-speed-top-locations.response.200.result.top_0.bandwidthUpload`; string, required) — A numeric string.
      - pattern: `^-?\d+(\.\d+)?$` · example: `"158.85269"`
    - `clientCountryAlpha2` (`radar-get-quality-speed-top-locations.response.200.result.top_0.clientCountryAlpha2`; string, required)
      - example: `"IS"`
    - `clientCountryName` (`radar-get-quality-speed-top-locations.response.200.result.top_0.clientCountryName`; string, required)
      - example: `"Iceland"`
    - `jitterIdle` (`radar-get-quality-speed-top-locations.response.200.result.top_0.jitterIdle`; string, required) — A numeric string.
      - pattern: `^-?\d+(\.\d+)?$` · example: `"9.640685"`
    - `jitterLoaded` (`radar-get-quality-speed-top-locations.response.200.result.top_0.jitterLoaded`; string, required) — A numeric string.
      - pattern: `^-?\d+(\.\d+)?$` · example: `"46.480023"`
    - `latencyIdle` (`radar-get-quality-speed-top-locations.response.200.result.top_0.latencyIdle`; string, required) — A numeric string.
      - pattern: `^-?\d+(\.\d+)?$` · example: `"15.208124"`
    - `latencyLoaded` (`radar-get-quality-speed-top-locations.response.200.result.top_0.latencyLoaded`; string, required) — A numeric string.
      - pattern: `^-?\d+(\.\d+)?$` · example: `"114.758887"`
    - `numTests` (`radar-get-quality-speed-top-locations.response.200.result.top_0.numTests`; integer, required)
      - example: `13123`
    - `rankPower` (`radar-get-quality-speed-top-locations.response.200.result.top_0.rankPower`; number, required)
      - example: `0.77`
- `success` (`radar-get-quality-speed-top-locations.response.200.success`; boolean, required)
  - example: `true`

### 404

Not found.

#### Example

```json
{
  "error": "Not Found."
}
```

- `error` (`radar-get-quality-speed-top-locations.response.404.error`; string, required)
  - example: `"Not Found."`


Source: https://docs.cf-api-docs.workers.dev/api/radar/quality/speed/top/methods/locations/index.md
