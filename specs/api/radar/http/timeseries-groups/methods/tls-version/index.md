---
title: "Get HTTP requests by TLS version time series"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get HTTP requests by TLS version time series

> **Deprecated.**

Path: API Reference › Radar › HTTP › Timeseries Groups

`GET /radar/http/timeseries_groups/tls_version`

URL: `https://api.cloudflare.com/client/v4/radar/http/timeseries_groups/tls_version`

Retrieves the distribution of HTTP requests by TLS version over time.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `aggInterval` (`radar-get-http-timeseries-group-by-tls-version.query.aggInterval`; string, optional) — Aggregation interval of the results (e.g., in 15 minutes or 1 hour intervals). Refer to [Aggregation intervals](https://developers.cloudflare.com/radar/concepts/aggregation-intervals/). When omitted, the interval is auto-selected from the requested date range; finer intervals are only available for shorter ranges. If the requested interval is too granular for the date range, the request is rejected.
  - one of `"15m"`, `"1h"`, `"1d"`, `"1w"` · example: `"1h"`
- `name` (`radar-get-http-timeseries-group-by-tls-version.query.name`; array of string, optional) — Array of names used to label the series in the response.
- `dateRange` (`radar-get-http-timeseries-group-by-tls-version.query.dateRange`; array of string, optional) — Filters results by relative date range ending at the current time, with each value producing a separate series. Use `<n>d` for days (up to `364d`) or `<n>w` for weeks (up to `52w`). Append `control` to request the equivalent previous period for comparison: the comparison window is shifted back by the current window's length rounded up to a whole number of weeks, so it keeps the same weekday alignment and does not overlap the current window (e.g. `7dcontrol` covers days -14 to -7, `10dcontrol` covers days -24 to -14). For example, pass `7d` and `7dcontrol` to compare this week with the previous week. All series must resolve to the same duration as the main series; relative ranges (including `control`) satisfy this automatically. Use this parameter or set specific start and end dates (`dateStart` and `dateEnd` parameters).
  - example: `"7d"`
- `dateStart` (`radar-get-http-timeseries-group-by-tls-version.query.dateStart`; array of string, optional) — Start of the date range. Alternative to `dateRange`; provide together with `dateEnd`. When requesting comparison series, every series must resolve to the same duration as the main series. Each `dateStart`/`dateEnd` is floored to the nearest 15 minutes before evaluation, so windows whose durations match only before alignment may be rejected.
  - example: `"2023-09-01T11:41:33.782Z"`
- `dateEnd` (`radar-get-http-timeseries-group-by-tls-version.query.dateEnd`; array of string, optional) — End of the date range (inclusive). Alternative to `dateRange`; provide together with `dateStart`. When requesting comparison series, every series must resolve to the same duration as the main series. Each `dateStart`/`dateEnd` is floored to the nearest 15 minutes before evaluation, so windows whose durations match only before alignment may be rejected.
  - example: `"2023-09-01T11:41:33.782Z"`
- `asn` (`radar-get-http-timeseries-group-by-tls-version.query.asn`; array of string, optional) — Filters results by Autonomous System. Specify one or more Autonomous System Numbers (ASNs) as a comma-separated list. Prefix with `-` to exclude ASNs from results. For example, `-174, 3356` excludes results from AS174, but includes results from AS3356.
  - example: `"15169"`
- `location` (`radar-get-http-timeseries-group-by-tls-version.query.location`; array of string, optional) — Filters results by location. Specify a comma-separated list of alpha-2 codes. Prefix with `-` to exclude locations from results. For example, `-US,PT` excludes results from the US, but includes results from PT.
  - example: `"US,CA"`
- `continent` (`radar-get-http-timeseries-group-by-tls-version.query.continent`; array of string, optional) — Filters results by continent. Specify a comma-separated list of alpha-2 codes. Prefix with `-` to exclude continents from results. For example, `-EU,NA` excludes results from EU, but includes results from NA.
  - example: `"EU,NA"`
- `geoId` (`radar-get-http-timeseries-group-by-tls-version.query.geoId`; array of string, optional) — Filters results by Geolocation. Specify a comma-separated list of GeoNames IDs. Prefix with `-` to exclude geoIds from results. For example, `-2267056,360689` excludes results from the 2267056 (Lisbon), but includes results from 5128638 (New York).
  - example: `"2267056,360689"`
- `botClass` (`radar-get-http-timeseries-group-by-tls-version.query.botClass`; array of string, optional) — Filters results by bot class. Refer to [Bot classes](https://developers.cloudflare.com/radar/concepts/bot-classes/).
  - example: `"LIKELY_AUTOMATED"`
- `deviceType` (`radar-get-http-timeseries-group-by-tls-version.query.deviceType`; array of string, optional) — Filters results by device type.
  - example: `"DESKTOP"`
- `httpProtocol` (`radar-get-http-timeseries-group-by-tls-version.query.httpProtocol`; array of string, optional) — Filters results by HTTP protocol (HTTP vs. HTTPS).
  - example: `"HTTPS"`
- `httpVersion` (`radar-get-http-timeseries-group-by-tls-version.query.httpVersion`; array of string, optional) — Filters results by HTTP version.
  - example: `"HTTPv1"`
- `ipVersion` (`radar-get-http-timeseries-group-by-tls-version.query.ipVersion`; array of string, optional) — Filters results by IP version (Ipv4 vs. IPv6).
  - example: `"IPv4"`
- `os` (`radar-get-http-timeseries-group-by-tls-version.query.os`; array of string, optional) — Filters results by operating system.
  - example: `"WINDOWS"`
- `browserFamily` (`radar-get-http-timeseries-group-by-tls-version.query.browserFamily`; array of string, optional) — Filters results by browser family.
  - example: `"CHROME"`
- `format` (`radar-get-http-timeseries-group-by-tls-version.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/http/timeseries_groups/tls_version \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.radar.http.timeseriesGroups.tlsVersion();

console.log(response.meta);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.radar.http.timeseries_groups.tls_version()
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
  response, err := client.Radar.HTTP.TimeseriesGroups.TLSVersion(context.TODO(), radar.HTTPTimeseriesGroupTLSVersionParams{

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
      "TLS 1.0": [
        "10"
      ],
      "TLS 1.1": [
        "10"
      ],
      "TLS 1.2": [
        "10"
      ],
      "TLS 1.3": [
        "10"
      ],
      "TLS QUIC": [
        "10"
      ],
      "timestamps": [
        "2019-08-24T14:15:22Z"
      ]
    }
  },
  "success": true
}
```

- `result` (`radar-get-http-timeseries-group-by-tls-version.response.200.result`; object, required)
  - `meta` (`radar-get-http-timeseries-group-by-tls-version.response.200.result.meta`; object, required) — Metadata for the results.
    - `aggInterval` (`radar-get-http-timeseries-group-by-tls-version.response.200.result.meta.aggInterval`; string, required) — Aggregation interval of the results (e.g., in 15 minutes or 1 hour intervals). Refer to [Aggregation intervals](https://developers.cloudflare.com/radar/concepts/aggregation-intervals/).
      - one of `"FIFTEEN_MINUTES"`, `"ONE_HOUR"`, `"ONE_DAY"`, `"ONE_WEEK"`, `"ONE_MONTH"`
    - `confidenceInfo` (`radar-get-http-timeseries-group-by-tls-version.response.200.result.meta.confidenceInfo`; object, required)
      - `annotations` (`radar-get-http-timeseries-group-by-tls-version.response.200.result.meta.confidenceInfo.annotations`; array of object, required)
        - `dataSource` (`radar-get-http-timeseries-group-by-tls-version.response.200.result.meta.confidenceInfo.annotations.dataSource`; string, required) — Data source for annotations.
          - one of `"ALL"`, `"AI_BOTS"`, `"AI_GATEWAY"`, `"BGP"`, `"BOTS"`, `"CONNECTION_ANOMALY"`, `"CT"`, `"DNS"`, `"DNS_MAGNITUDE"`, `"DNS_AS112"`, `"DOS"`, `"EMAIL_ROUTING"`, `"EMAIL_SECURITY"`, `"FW"`, `"FW_PG"`, `"HTTP"`, `"HTTP_CONTROL"`, `"HTTP_CRAWLER_REFERER"`, `"HTTP_ORIGINS"`, `"IQI"`, `"LEAKED_CREDENTIALS"`, `"NET"`, `"ROBOTS_TXT"`, `"SPEED"`, `"WORKERS_AI"`
        - `description` (`radar-get-http-timeseries-group-by-tls-version.response.200.result.meta.confidenceInfo.annotations.description`; string, required)
          - example: `"Cable cut in Tonga"`
        - `endDate` (`radar-get-http-timeseries-group-by-tls-version.response.200.result.meta.confidenceInfo.annotations.endDate`; string, required)
          - format: `date-time`
        - `eventType` (`radar-get-http-timeseries-group-by-tls-version.response.200.result.meta.confidenceInfo.annotations.eventType`; string, required) — Event type for annotations.
          - one of `"GENERAL"`, `"OUTAGE"`, `"PARTIAL_PROJECTION"`, `"PIPELINE"`, `"TRAFFIC_ANOMALY"`
        - `isInstantaneous` (`radar-get-http-timeseries-group-by-tls-version.response.200.result.meta.confidenceInfo.annotations.isInstantaneous`; boolean, required) — Whether event is a single point in time or a time range.
        - `linkedUrl` (`radar-get-http-timeseries-group-by-tls-version.response.200.result.meta.confidenceInfo.annotations.linkedUrl`; string, required)
          - format: `uri`
        - `startDate` (`radar-get-http-timeseries-group-by-tls-version.response.200.result.meta.confidenceInfo.annotations.startDate`; string, required)
          - format: `date-time`
        - `tags` (`radar-get-http-timeseries-group-by-tls-version.response.200.result.meta.confidenceInfo.annotations.tags`; array of string, optional)
      - `level` (`radar-get-http-timeseries-group-by-tls-version.response.200.result.meta.confidenceInfo.level`; integer, required) — Provides an indication of how much confidence Cloudflare has in the data.
    - `dateRange` (`radar-get-http-timeseries-group-by-tls-version.response.200.result.meta.dateRange`; array of object, required)
      - `endTime` (`radar-get-http-timeseries-group-by-tls-version.response.200.result.meta.dateRange.endTime`; string, required) — Adjusted end of date range.
        - format: `date-time` · example: `"2022-09-17T10:22:57.555Z"`
      - `startTime` (`radar-get-http-timeseries-group-by-tls-version.response.200.result.meta.dateRange.startTime`; string, required) — Adjusted start of date range.
        - format: `date-time` · example: `"2022-09-16T10:22:57.555Z"`
    - `lastUpdated` (`radar-get-http-timeseries-group-by-tls-version.response.200.result.meta.lastUpdated`; string, required) — Timestamp of the last dataset update.
      - format: `date-time`
    - `normalization` (`radar-get-http-timeseries-group-by-tls-version.response.200.result.meta.normalization`; string, required) — Normalization method applied to the results. Refer to [Normalization methods](https://developers.cloudflare.com/radar/concepts/normalization/).
      - one of `"PERCENTAGE"`, `"MIN0_MAX"`, `"MIN_MAX"`, `"RAW_VALUES"`, `"PERCENTAGE_CHANGE"`, `"ROLLING_AVERAGE"`, `"OVERLAPPED_PERCENTAGE"`, `"RATIO"`
    - `units` (`radar-get-http-timeseries-group-by-tls-version.response.200.result.meta.units`; array of object, required) — Measurement units for the results.
      - `name` (`radar-get-http-timeseries-group-by-tls-version.response.200.result.meta.units.name`; string, required)
        - example: `"*"`
      - `value` (`radar-get-http-timeseries-group-by-tls-version.response.200.result.meta.units.value`; string, required)
        - example: `"requests"`
  - `serie_0` (`radar-get-http-timeseries-group-by-tls-version.response.200.result.serie_0`; object, required)
    - `TLS 1.0` (`radar-get-http-timeseries-group-by-tls-version.response.200.result.serie_0.TLS 1.0`; array of string, required)
      - pattern: `^-?\d+(\.\d+)?$`
    - `TLS 1.1` (`radar-get-http-timeseries-group-by-tls-version.response.200.result.serie_0.TLS 1.1`; array of string, required)
      - pattern: `^-?\d+(\.\d+)?$`
    - `TLS 1.2` (`radar-get-http-timeseries-group-by-tls-version.response.200.result.serie_0.TLS 1.2`; array of string, required)
      - pattern: `^-?\d+(\.\d+)?$`
    - `TLS 1.3` (`radar-get-http-timeseries-group-by-tls-version.response.200.result.serie_0.TLS 1.3`; array of string, required)
      - pattern: `^-?\d+(\.\d+)?$`
    - `TLS QUIC` (`radar-get-http-timeseries-group-by-tls-version.response.200.result.serie_0.TLS QUIC`; array of string, required)
      - pattern: `^-?\d+(\.\d+)?$`
    - `timestamps` (`radar-get-http-timeseries-group-by-tls-version.response.200.result.serie_0.timestamps`; array of string, required)
      - format: `date-time`
- `success` (`radar-get-http-timeseries-group-by-tls-version.response.200.success`; boolean, required)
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

- `errors` (`radar-get-http-timeseries-group-by-tls-version.response.400.errors`; array of object, required)
  - `message` (`radar-get-http-timeseries-group-by-tls-version.response.400.errors.message`; string, required)
- `result` (`radar-get-http-timeseries-group-by-tls-version.response.400.result`; object, required)
- `success` (`radar-get-http-timeseries-group-by-tls-version.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/http/timeseries-groups/methods/tls-version/index.md
