---
title: "Get announced IP address space time series"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get announced IP address space time series

Path: API Reference › Radar › BGP › IPs

`GET /radar/bgp/ips/timeseries`

URL: `https://api.cloudflare.com/client/v4/radar/bgp/ips/timeseries`

Retrieves time series data for the announced IP space count, represented as the number of IPv4 /24s and IPv6 /48s, for a given ASN.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `name` (`radar-get-bgp-ips-timeseries.query.name`; array of string, optional) — Array of names used to label the series in the response.
- `dateRange` (`radar-get-bgp-ips-timeseries.query.dateRange`; array of string, optional) — Filters results by relative date range ending at the current time, with each value producing a separate series. Use `<n>d` for days (up to `364d`) or `<n>w` for weeks (up to `52w`). Append `control` to request the equivalent previous period for comparison: the comparison window is shifted back by the current window's length rounded up to a whole number of weeks, so it keeps the same weekday alignment and does not overlap the current window (e.g. `7dcontrol` covers days -14 to -7, `10dcontrol` covers days -24 to -14). For example, pass `7d` and `7dcontrol` to compare this week with the previous week. All series must resolve to the same duration as the main series; relative ranges (including `control`) satisfy this automatically. Use this parameter or set specific start and end dates (`dateStart` and `dateEnd` parameters).
  - example: `"7d"`
- `dateStart` (`radar-get-bgp-ips-timeseries.query.dateStart`; array of string, optional) — Start of the date range. Alternative to `dateRange`; provide together with `dateEnd`. When requesting comparison series, every series must resolve to the same duration as the main series. Each `dateStart`/`dateEnd` is floored to the nearest 15 minutes before evaluation, so windows whose durations match only before alignment may be rejected.
  - example: `"2023-09-01T11:41:33.782Z"`
- `dateEnd` (`radar-get-bgp-ips-timeseries.query.dateEnd`; array of string, optional) — End of the date range (inclusive). Alternative to `dateRange`; provide together with `dateStart`. When requesting comparison series, every series must resolve to the same duration as the main series. Each `dateStart`/`dateEnd` is floored to the nearest 15 minutes before evaluation, so windows whose durations match only before alignment may be rejected.
  - example: `"2023-09-01T11:41:33.782Z"`
- `asn` (`radar-get-bgp-ips-timeseries.query.asn`; array of string, optional) — Filters results by Autonomous System. Specify one or more Autonomous System Numbers (ASNs) as a comma-separated list. Prefix with `-` to exclude ASNs from results. For example, `-174, 3356` excludes results from AS174, but includes results from AS3356.
  - example: `"15169"`
- `location` (`radar-get-bgp-ips-timeseries.query.location`; array of string, optional) — Filters results by location. Specify a comma-separated list of alpha-2 location codes.
  - example: `"US"`
- `ipVersion` (`radar-get-bgp-ips-timeseries.query.ipVersion`; array of string, optional) — Filters results by IP version (Ipv4 vs. IPv6).
  - example: `"IPv4"`
- `includeDelay` (`radar-get-bgp-ips-timeseries.query.includeDelay`; boolean, optional) — Includes data delay meta information.
- `format` (`radar-get-bgp-ips-timeseries.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar bgp ips timeseries
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/bgp/ips/timeseries \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.radar.bgp.ips.timeseries();

console.log(response.meta);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.radar.bgp.ips.timeseries()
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
  response, err := client.Radar.BGP.IPs.Timeseries(context.TODO(), radar.BGPIPTimeseriesParams{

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
      "delay": {
        "asn_data": {
          "delaySecs": 0,
          "delayStr": "string",
          "healthy": true,
          "latest": {
            "entries_count": 0,
            "path": "string",
            "timestamp": 0
          }
        },
        "country_data": {
          "delaySecs": 0,
          "delayStr": "string",
          "healthy": true,
          "latest": {
            "count": 0,
            "timestamp": 0
          }
        },
        "healthy": true,
        "nowTs": 0
      },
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
      "ipv4": [
        "10"
      ],
      "ipv6": [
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

- `result` (`radar-get-bgp-ips-timeseries.response.200.result`; object, required)
  - `meta` (`radar-get-bgp-ips-timeseries.response.200.result.meta`; object, required) — Metadata for the results.
    - `aggInterval` (`radar-get-bgp-ips-timeseries.response.200.result.meta.aggInterval`; string, required) — Aggregation interval of the results (e.g., in 15 minutes or 1 hour intervals). Refer to [Aggregation intervals](https://developers.cloudflare.com/radar/concepts/aggregation-intervals/).
      - one of `"FIFTEEN_MINUTES"`, `"ONE_HOUR"`, `"ONE_DAY"`, `"ONE_WEEK"`, `"ONE_MONTH"`
    - `confidenceInfo` (`radar-get-bgp-ips-timeseries.response.200.result.meta.confidenceInfo`; object, required)
      - `annotations` (`radar-get-bgp-ips-timeseries.response.200.result.meta.confidenceInfo.annotations`; array of object, required)
        - `dataSource` (`radar-get-bgp-ips-timeseries.response.200.result.meta.confidenceInfo.annotations.dataSource`; string, required) — Data source for annotations.
          - one of `"ALL"`, `"AI_BOTS"`, `"AI_GATEWAY"`, `"BGP"`, `"BOTS"`, `"CONNECTION_ANOMALY"`, `"CT"`, `"DNS"`, `"DNS_MAGNITUDE"`, `"DNS_AS112"`, `"DOS"`, `"EMAIL_ROUTING"`, `"EMAIL_SECURITY"`, `"FW"`, `"FW_PG"`, `"HTTP"`, `"HTTP_CONTROL"`, `"HTTP_CRAWLER_REFERER"`, `"HTTP_ORIGINS"`, `"IQI"`, `"LEAKED_CREDENTIALS"`, `"NET"`, `"ROBOTS_TXT"`, `"SPEED"`, `"WORKERS_AI"`
        - `description` (`radar-get-bgp-ips-timeseries.response.200.result.meta.confidenceInfo.annotations.description`; string, required)
          - example: `"Cable cut in Tonga"`
        - `endDate` (`radar-get-bgp-ips-timeseries.response.200.result.meta.confidenceInfo.annotations.endDate`; string, required)
          - format: `date-time`
        - `eventType` (`radar-get-bgp-ips-timeseries.response.200.result.meta.confidenceInfo.annotations.eventType`; string, required) — Event type for annotations.
          - one of `"GENERAL"`, `"OUTAGE"`, `"PARTIAL_PROJECTION"`, `"PIPELINE"`, `"TRAFFIC_ANOMALY"`
        - `isInstantaneous` (`radar-get-bgp-ips-timeseries.response.200.result.meta.confidenceInfo.annotations.isInstantaneous`; boolean, required) — Whether event is a single point in time or a time range.
        - `linkedUrl` (`radar-get-bgp-ips-timeseries.response.200.result.meta.confidenceInfo.annotations.linkedUrl`; string, required)
          - format: `uri`
        - `startDate` (`radar-get-bgp-ips-timeseries.response.200.result.meta.confidenceInfo.annotations.startDate`; string, required)
          - format: `date-time`
        - `tags` (`radar-get-bgp-ips-timeseries.response.200.result.meta.confidenceInfo.annotations.tags`; array of string, optional)
      - `level` (`radar-get-bgp-ips-timeseries.response.200.result.meta.confidenceInfo.level`; integer, required) — Provides an indication of how much confidence Cloudflare has in the data.
    - `dateRange` (`radar-get-bgp-ips-timeseries.response.200.result.meta.dateRange`; array of object, required)
      - `endTime` (`radar-get-bgp-ips-timeseries.response.200.result.meta.dateRange.endTime`; string, required) — Adjusted end of date range.
        - format: `date-time` · example: `"2022-09-17T10:22:57.555Z"`
      - `startTime` (`radar-get-bgp-ips-timeseries.response.200.result.meta.dateRange.startTime`; string, required) — Adjusted start of date range.
        - format: `date-time` · example: `"2022-09-16T10:22:57.555Z"`
    - `lastUpdated` (`radar-get-bgp-ips-timeseries.response.200.result.meta.lastUpdated`; string, required) — Timestamp of the last dataset update.
      - format: `date-time`
    - `normalization` (`radar-get-bgp-ips-timeseries.response.200.result.meta.normalization`; string, required) — Normalization method applied to the results. Refer to [Normalization methods](https://developers.cloudflare.com/radar/concepts/normalization/).
      - one of `"PERCENTAGE"`, `"MIN0_MAX"`, `"MIN_MAX"`, `"RAW_VALUES"`, `"PERCENTAGE_CHANGE"`, `"ROLLING_AVERAGE"`, `"OVERLAPPED_PERCENTAGE"`, `"RATIO"`
    - `units` (`radar-get-bgp-ips-timeseries.response.200.result.meta.units`; array of object, required) — Measurement units for the results.
      - `name` (`radar-get-bgp-ips-timeseries.response.200.result.meta.units.name`; string, required)
        - example: `"*"`
      - `value` (`radar-get-bgp-ips-timeseries.response.200.result.meta.units.value`; string, required)
        - example: `"requests"`
    - `delay` (`radar-get-bgp-ips-timeseries.response.200.result.meta.delay`; object, optional)
      - `asn_data` (`radar-get-bgp-ips-timeseries.response.200.result.meta.delay.asn_data`; object, required)
        - `delaySecs` (`radar-get-bgp-ips-timeseries.response.200.result.meta.delay.asn_data.delaySecs`; number, required)
        - `delayStr` (`radar-get-bgp-ips-timeseries.response.200.result.meta.delay.asn_data.delayStr`; string, required)
        - `healthy` (`radar-get-bgp-ips-timeseries.response.200.result.meta.delay.asn_data.healthy`; boolean, required)
        - `latest` (`radar-get-bgp-ips-timeseries.response.200.result.meta.delay.asn_data.latest`; object, required)
          - `entries_count` (`radar-get-bgp-ips-timeseries.response.200.result.meta.delay.asn_data.latest.entries_count`; number, required)
          - `path` (`radar-get-bgp-ips-timeseries.response.200.result.meta.delay.asn_data.latest.path`; string, required)
          - `timestamp` (`radar-get-bgp-ips-timeseries.response.200.result.meta.delay.asn_data.latest.timestamp`; number, required)
      - `country_data` (`radar-get-bgp-ips-timeseries.response.200.result.meta.delay.country_data`; object, required)
        - `delaySecs` (`radar-get-bgp-ips-timeseries.response.200.result.meta.delay.country_data.delaySecs`; number, required)
        - `delayStr` (`radar-get-bgp-ips-timeseries.response.200.result.meta.delay.country_data.delayStr`; string, required)
        - `healthy` (`radar-get-bgp-ips-timeseries.response.200.result.meta.delay.country_data.healthy`; boolean, required)
        - `latest` (`radar-get-bgp-ips-timeseries.response.200.result.meta.delay.country_data.latest`; object, required)
          - `count` (`radar-get-bgp-ips-timeseries.response.200.result.meta.delay.country_data.latest.count`; number, required)
          - `timestamp` (`radar-get-bgp-ips-timeseries.response.200.result.meta.delay.country_data.latest.timestamp`; number, required)
      - `healthy` (`radar-get-bgp-ips-timeseries.response.200.result.meta.delay.healthy`; boolean, required)
      - `nowTs` (`radar-get-bgp-ips-timeseries.response.200.result.meta.delay.nowTs`; number, required)
  - `serie_0` (`radar-get-bgp-ips-timeseries.response.200.result.serie_0`; object, required)
    - `ipv4` (`radar-get-bgp-ips-timeseries.response.200.result.serie_0.ipv4`; array of string, required)
      - pattern: `^-?\d+(\.\d+)?$`
    - `ipv6` (`radar-get-bgp-ips-timeseries.response.200.result.serie_0.ipv6`; array of string, required)
      - pattern: `^-?\d+(\.\d+)?$`
    - `timestamps` (`radar-get-bgp-ips-timeseries.response.200.result.serie_0.timestamps`; array of string, required)
      - format: `date-time`
- `success` (`radar-get-bgp-ips-timeseries.response.200.success`; boolean, required)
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

- `errors` (`radar-get-bgp-ips-timeseries.response.400.errors`; array of object, required)
  - `message` (`radar-get-bgp-ips-timeseries.response.400.errors.message`; string, required)
- `result` (`radar-get-bgp-ips-timeseries.response.400.result`; object, required)
- `success` (`radar-get-bgp-ips-timeseries.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/bgp/ips/methods/timeseries/index.md
