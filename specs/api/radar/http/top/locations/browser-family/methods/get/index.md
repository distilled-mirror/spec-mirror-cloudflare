---
title: "Get top locations by HTTP requests for a browser family"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get top locations by HTTP requests for a browser family

Path: API Reference › Radar › HTTP › Top › Locations › Browser Family

`GET /radar/http/top/locations/browser_family/{browser_family}`

URL: `https://api.cloudflare.com/client/v4/radar/http/top/locations/browser_family/{browser_family}`

Retrieves the top locations, by HTTP requests, of the requested browser family.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `browser_family` (`radar-get-http-top-locations-by-browser-family.path.browser_family`; string, required) — Browser family.
  - one of `"CHROME"`, `"EDGE"`, `"FIREFOX"`, `"SAFARI"`

## Query parameters

- `limit` (`radar-get-http-top-locations-by-browser-family.query.limit`; integer, optional) — Limits the number of objects returned in the response.
  - minimum: `0` · default: `5` · example: `5`
- `name` (`radar-get-http-top-locations-by-browser-family.query.name`; array of string, optional) — Array of names used to label the series in the response.
- `dateRange` (`radar-get-http-top-locations-by-browser-family.query.dateRange`; array of string, optional) — Filters results by relative date range ending at the current time, with each value producing a separate series. Use `<n>d` for days (up to `364d`) or `<n>w` for weeks (up to `52w`). Append `control` to request the equivalent previous period for comparison: the comparison window is shifted back by the current window's length rounded up to a whole number of weeks, so it keeps the same weekday alignment and does not overlap the current window (e.g. `7dcontrol` covers days -14 to -7, `10dcontrol` covers days -24 to -14). For example, pass `7d` and `7dcontrol` to compare this week with the previous week. All series must resolve to the same duration as the main series; relative ranges (including `control`) satisfy this automatically. Use this parameter or set specific start and end dates (`dateStart` and `dateEnd` parameters).
  - example: `"7d"`
- `dateStart` (`radar-get-http-top-locations-by-browser-family.query.dateStart`; array of string, optional) — Start of the date range. Alternative to `dateRange`; provide together with `dateEnd`. When requesting comparison series, every series must resolve to the same duration as the main series. Each `dateStart`/`dateEnd` is floored to the nearest 15 minutes before evaluation, so windows whose durations match only before alignment may be rejected.
  - example: `"2023-09-01T11:41:33.782Z"`
- `dateEnd` (`radar-get-http-top-locations-by-browser-family.query.dateEnd`; array of string, optional) — End of the date range (inclusive). Alternative to `dateRange`; provide together with `dateStart`. When requesting comparison series, every series must resolve to the same duration as the main series. Each `dateStart`/`dateEnd` is floored to the nearest 15 minutes before evaluation, so windows whose durations match only before alignment may be rejected.
  - example: `"2023-09-01T11:41:33.782Z"`
- `asn` (`radar-get-http-top-locations-by-browser-family.query.asn`; array of string, optional) — Filters results by Autonomous System. Specify one or more Autonomous System Numbers (ASNs) as a comma-separated list. Prefix with `-` to exclude ASNs from results. For example, `-174, 3356` excludes results from AS174, but includes results from AS3356.
  - example: `"15169"`
- `location` (`radar-get-http-top-locations-by-browser-family.query.location`; array of string, optional) — Filters results by location. Specify a comma-separated list of alpha-2 codes. Prefix with `-` to exclude locations from results. For example, `-US,PT` excludes results from the US, but includes results from PT.
  - example: `"US,CA"`
- `continent` (`radar-get-http-top-locations-by-browser-family.query.continent`; array of string, optional) — Filters results by continent. Specify a comma-separated list of alpha-2 codes. Prefix with `-` to exclude continents from results. For example, `-EU,NA` excludes results from EU, but includes results from NA.
  - example: `"EU,NA"`
- `geoId` (`radar-get-http-top-locations-by-browser-family.query.geoId`; array of string, optional) — Filters results by Geolocation. Specify a comma-separated list of GeoNames IDs. Prefix with `-` to exclude geoIds from results. For example, `-2267056,360689` excludes results from the 2267056 (Lisbon), but includes results from 5128638 (New York).
  - example: `"2267056,360689"`
- `asCategory` (`radar-get-http-top-locations-by-browser-family.query.asCategory`; array of string, optional) — Filters results by the inferred network type of the Autonomous System: `ACCESS_ISP` (networks connecting end users, plus transit), `HOSTING_CLOUD_CONTENT` (hosting providers, clouds and CDNs), `ORGANIZATION` (enterprises, universities, governments, banks and IXP route servers), or `UNCLASSIFIED` (the AS isn't classified, or the traffic couldn't be mapped to an AS). In HTTP, only supported for date ranges starting on or after 2023-05-01.
  - example: `"ACCESS_ISP"`
- `botClass` (`radar-get-http-top-locations-by-browser-family.query.botClass`; array of string, optional) — Filters results by bot class. Refer to [Bot classes](https://developers.cloudflare.com/radar/concepts/bot-classes/).
  - example: `"LIKELY_AUTOMATED"`
- `deviceType` (`radar-get-http-top-locations-by-browser-family.query.deviceType`; array of string, optional) — Filters results by device type.
  - example: `"DESKTOP"`
- `httpProtocol` (`radar-get-http-top-locations-by-browser-family.query.httpProtocol`; array of string, optional) — Filters results by HTTP protocol (HTTP vs. HTTPS).
  - example: `"HTTPS"`
- `httpVersion` (`radar-get-http-top-locations-by-browser-family.query.httpVersion`; array of string, optional) — Filters results by HTTP version.
  - example: `"HTTPv1"`
- `ipVersion` (`radar-get-http-top-locations-by-browser-family.query.ipVersion`; array of string, optional) — Filters results by IP version (Ipv4 vs. IPv6).
  - example: `"IPv4"`
- `os` (`radar-get-http-top-locations-by-browser-family.query.os`; array of string, optional) — Filters results by operating system.
  - example: `"WINDOWS"`
- `tlsVersion` (`radar-get-http-top-locations-by-browser-family.query.tlsVersion`; array of string, optional) — Filters results by TLS version.
  - example: `"TLSv1_2"`
- `format` (`radar-get-http-top-locations-by-browser-family.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar http top locations browser-family get <browser-family>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/http/top/locations/browser_family/$BROWSER_FAMILY \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const browserFamily = await client.radar.http.locations.browserFamily.get('CHROME');

console.log(browserFamily.meta);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
browser_family = client.radar.http.locations.browser_family.get(
    browser_family="CHROME",
)
print(browser_family.meta)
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
  browserFamily, err := client.Radar.HTTP.Locations.BrowserFamily.Get(
    context.TODO(),
    radar.HTTPLocationBrowserFamilyGetParamsBrowserFamilyChrome,
    radar.HTTPLocationBrowserFamilyGetParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", browserFamily.Meta)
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
        "clientCountryAlpha2": "US",
        "clientCountryName": "United States",
        "value": "10"
      }
    ]
  },
  "success": true
}
```

- `result` (`radar-get-http-top-locations-by-browser-family.response.200.result`; object, required)
  - `meta` (`radar-get-http-top-locations-by-browser-family.response.200.result.meta`; object, required) — Metadata for the results.
    - `confidenceInfo` (`radar-get-http-top-locations-by-browser-family.response.200.result.meta.confidenceInfo`; object, required, nullable)
      - `annotations` (`radar-get-http-top-locations-by-browser-family.response.200.result.meta.confidenceInfo.annotations`; array of object, required)
        - `dataSource` (`radar-get-http-top-locations-by-browser-family.response.200.result.meta.confidenceInfo.annotations.dataSource`; string, required) — Data source for annotations.
          - one of `"ALL"`, `"AI_BOTS"`, `"AI_GATEWAY"`, `"BGP"`, `"BOTS"`, `"CONNECTION_ANOMALY"`, `"CT"`, `"DNS"`, `"DNS_MAGNITUDE"`, `"DNS_AS112"`, `"DOS"`, `"EMAIL_ROUTING"`, `"EMAIL_SECURITY"`, `"FW"`, `"FW_PG"`, `"HTTP"`, `"HTTP_CONTROL"`, `"HTTP_CRAWLER_REFERER"`, `"HTTP_ORIGINS"`, `"IQI"`, `"LEAKED_CREDENTIALS"`, `"NET"`, `"ROBOTS_TXT"`, `"SPEED"`, `"WORKERS_AI"`
        - `description` (`radar-get-http-top-locations-by-browser-family.response.200.result.meta.confidenceInfo.annotations.description`; string, required)
          - example: `"Cable cut in Tonga"`
        - `endDate` (`radar-get-http-top-locations-by-browser-family.response.200.result.meta.confidenceInfo.annotations.endDate`; string, required)
          - format: `date-time`
        - `eventType` (`radar-get-http-top-locations-by-browser-family.response.200.result.meta.confidenceInfo.annotations.eventType`; string, required) — Event type for annotations.
          - one of `"GENERAL"`, `"OUTAGE"`, `"PARTIAL_PROJECTION"`, `"PIPELINE"`, `"TRAFFIC_ANOMALY"`
        - `isInstantaneous` (`radar-get-http-top-locations-by-browser-family.response.200.result.meta.confidenceInfo.annotations.isInstantaneous`; boolean, required) — Whether event is a single point in time or a time range.
        - `linkedUrl` (`radar-get-http-top-locations-by-browser-family.response.200.result.meta.confidenceInfo.annotations.linkedUrl`; string, required)
          - format: `uri`
        - `startDate` (`radar-get-http-top-locations-by-browser-family.response.200.result.meta.confidenceInfo.annotations.startDate`; string, required)
          - format: `date-time`
        - `tags` (`radar-get-http-top-locations-by-browser-family.response.200.result.meta.confidenceInfo.annotations.tags`; array of string, optional)
      - `level` (`radar-get-http-top-locations-by-browser-family.response.200.result.meta.confidenceInfo.level`; integer, required) — Provides an indication of how much confidence Cloudflare has in the data.
    - `dateRange` (`radar-get-http-top-locations-by-browser-family.response.200.result.meta.dateRange`; array of object, required)
      - `endTime` (`radar-get-http-top-locations-by-browser-family.response.200.result.meta.dateRange.endTime`; string, required) — Adjusted end of date range.
        - format: `date-time` · example: `"2022-09-17T10:22:57.555Z"`
      - `startTime` (`radar-get-http-top-locations-by-browser-family.response.200.result.meta.dateRange.startTime`; string, required) — Adjusted start of date range.
        - format: `date-time` · example: `"2022-09-16T10:22:57.555Z"`
    - `lastUpdated` (`radar-get-http-top-locations-by-browser-family.response.200.result.meta.lastUpdated`; string, required) — Timestamp of the last dataset update.
      - format: `date-time`
    - `normalization` (`radar-get-http-top-locations-by-browser-family.response.200.result.meta.normalization`; string, required) — Normalization method applied to the results. Refer to [Normalization methods](https://developers.cloudflare.com/radar/concepts/normalization/).
      - one of `"PERCENTAGE"`, `"MIN0_MAX"`, `"MIN_MAX"`, `"RAW_VALUES"`, `"PERCENTAGE_CHANGE"`, `"ROLLING_AVERAGE"`, `"OVERLAPPED_PERCENTAGE"`, `"RATIO"`
    - `units` (`radar-get-http-top-locations-by-browser-family.response.200.result.meta.units`; array of object, required) — Measurement units for the results.
      - `name` (`radar-get-http-top-locations-by-browser-family.response.200.result.meta.units.name`; string, required)
        - example: `"*"`
      - `value` (`radar-get-http-top-locations-by-browser-family.response.200.result.meta.units.value`; string, required)
        - example: `"requests"`
  - `top_0` (`radar-get-http-top-locations-by-browser-family.response.200.result.top_0`; array of object, required)
    - `clientCountryAlpha2` (`radar-get-http-top-locations-by-browser-family.response.200.result.top_0.clientCountryAlpha2`; string, required)
      - example: `"US"`
    - `clientCountryName` (`radar-get-http-top-locations-by-browser-family.response.200.result.top_0.clientCountryName`; string, required)
      - example: `"United States"`
    - `value` (`radar-get-http-top-locations-by-browser-family.response.200.result.top_0.value`; string, required) — A numeric string.
      - pattern: `^-?\d+(\.\d+)?$` · example: `"10"`
- `success` (`radar-get-http-top-locations-by-browser-family.response.200.success`; boolean, required)
  - example: `true`

### 404

Not found.

#### Example

```json
{
  "error": "Not Found."
}
```

- `error` (`radar-get-http-top-locations-by-browser-family.response.404.error`; string, required)
  - example: `"Not Found."`


Source: https://docs.cf-api-docs.workers.dev/api/radar/http/top/locations/browser-family/methods/get/index.md
