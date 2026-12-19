---
title: "Get HTTP authentication requests by compromised credential status time series"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get HTTP authentication requests by compromised credential status time series

> **Deprecated.**

Path: API Reference › Radar › Leaked Credentials › Timeseries Groups

`GET /radar/leaked_credential_checks/timeseries_groups/compromised`

URL: `https://api.cloudflare.com/client/v4/radar/leaked_credential_checks/timeseries_groups/compromised`

Retrieves the distribution of HTTP authentication requests by compromised credential status over time.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `aggInterval` (`radar-get-leaked-credential-checks-timeseries-group-by-compromised.query.aggInterval`; string, optional) — Aggregation interval of the results (e.g., in 15 minutes or 1 hour intervals). Refer to [Aggregation intervals](https://developers.cloudflare.com/radar/concepts/aggregation-intervals/). When omitted, the interval is auto-selected from the requested date range; finer intervals are only available for shorter ranges. If the requested interval is too granular for the date range, the request is rejected.
  - one of `"15m"`, `"1h"`, `"1d"`, `"1w"` · example: `"1h"`
- `name` (`radar-get-leaked-credential-checks-timeseries-group-by-compromised.query.name`; array of string, optional) — Array of names used to label the series in the response.
- `dateRange` (`radar-get-leaked-credential-checks-timeseries-group-by-compromised.query.dateRange`; array of string, optional) — Filters results by relative date range ending at the current time, with each value producing a separate series. Use `<n>d` for days (up to `364d`) or `<n>w` for weeks (up to `52w`). Append `control` to request the equivalent previous period for comparison: the comparison window is shifted back by the current window's length rounded up to a whole number of weeks, so it keeps the same weekday alignment and does not overlap the current window (e.g. `7dcontrol` covers days -14 to -7, `10dcontrol` covers days -24 to -14). For example, pass `7d` and `7dcontrol` to compare this week with the previous week. All series must resolve to the same duration as the main series; relative ranges (including `control`) satisfy this automatically. Use this parameter or set specific start and end dates (`dateStart` and `dateEnd` parameters).
  - example: `"7d"`
- `dateStart` (`radar-get-leaked-credential-checks-timeseries-group-by-compromised.query.dateStart`; array of string, optional) — Start of the date range. Alternative to `dateRange`; provide together with `dateEnd`. When requesting comparison series, every series must resolve to the same duration as the main series. Each `dateStart`/`dateEnd` is floored to the nearest 15 minutes before evaluation, so windows whose durations match only before alignment may be rejected.
  - example: `"2023-09-01T11:41:33.782Z"`
- `dateEnd` (`radar-get-leaked-credential-checks-timeseries-group-by-compromised.query.dateEnd`; array of string, optional) — End of the date range (inclusive). Alternative to `dateRange`; provide together with `dateStart`. When requesting comparison series, every series must resolve to the same duration as the main series. Each `dateStart`/`dateEnd` is floored to the nearest 15 minutes before evaluation, so windows whose durations match only before alignment may be rejected.
  - example: `"2023-09-01T11:41:33.782Z"`
- `botClass` (`radar-get-leaked-credential-checks-timeseries-group-by-compromised.query.botClass`; array of string, optional) — Filters results by bot class. Refer to [Bot classes](https://developers.cloudflare.com/radar/concepts/bot-classes/).
  - example: `"LIKELY_AUTOMATED"`
- `format` (`radar-get-leaked-credential-checks-timeseries-group-by-compromised.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/leaked_credential_checks/timeseries_groups/compromised \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.radar.leakedCredentials.timeseriesGroups.compromised();

console.log(response.meta);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.radar.leaked_credentials.timeseries_groups.compromised()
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
  response, err := client.Radar.LeakedCredentials.TimeseriesGroups.Compromised(context.TODO(), radar.LeakedCredentialTimeseriesGroupCompromisedParams{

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
      "CLEAN": [
        "10"
      ],
      "COMPROMISED": [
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

- `result` (`radar-get-leaked-credential-checks-timeseries-group-by-compromised.response.200.result`; object, required)
  - `meta` (`radar-get-leaked-credential-checks-timeseries-group-by-compromised.response.200.result.meta`; object, required) — Metadata for the results.
    - `aggInterval` (`radar-get-leaked-credential-checks-timeseries-group-by-compromised.response.200.result.meta.aggInterval`; string, required) — Aggregation interval of the results (e.g., in 15 minutes or 1 hour intervals). Refer to [Aggregation intervals](https://developers.cloudflare.com/radar/concepts/aggregation-intervals/).
      - one of `"FIFTEEN_MINUTES"`, `"ONE_HOUR"`, `"ONE_DAY"`, `"ONE_WEEK"`, `"ONE_MONTH"`
    - `confidenceInfo` (`radar-get-leaked-credential-checks-timeseries-group-by-compromised.response.200.result.meta.confidenceInfo`; object, required)
      - `annotations` (`radar-get-leaked-credential-checks-timeseries-group-by-compromised.response.200.result.meta.confidenceInfo.annotations`; array of object, required)
        - `dataSource` (`radar-get-leaked-credential-checks-timeseries-group-by-compromised.response.200.result.meta.confidenceInfo.annotations.dataSource`; string, required) — Data source for annotations.
          - one of `"ALL"`, `"AI_BOTS"`, `"AI_GATEWAY"`, `"BGP"`, `"BOTS"`, `"CONNECTION_ANOMALY"`, `"CT"`, `"DNS"`, `"DNS_MAGNITUDE"`, `"DNS_AS112"`, `"DOS"`, `"EMAIL_ROUTING"`, `"EMAIL_SECURITY"`, `"FW"`, `"FW_PG"`, `"HTTP"`, `"HTTP_CONTROL"`, `"HTTP_CRAWLER_REFERER"`, `"HTTP_ORIGINS"`, `"IQI"`, `"LEAKED_CREDENTIALS"`, `"NET"`, `"ROBOTS_TXT"`, `"SPEED"`, `"WORKERS_AI"`
        - `description` (`radar-get-leaked-credential-checks-timeseries-group-by-compromised.response.200.result.meta.confidenceInfo.annotations.description`; string, required)
          - example: `"Cable cut in Tonga"`
        - `endDate` (`radar-get-leaked-credential-checks-timeseries-group-by-compromised.response.200.result.meta.confidenceInfo.annotations.endDate`; string, required)
          - format: `date-time`
        - `eventType` (`radar-get-leaked-credential-checks-timeseries-group-by-compromised.response.200.result.meta.confidenceInfo.annotations.eventType`; string, required) — Event type for annotations.
          - one of `"GENERAL"`, `"OUTAGE"`, `"PARTIAL_PROJECTION"`, `"PIPELINE"`, `"TRAFFIC_ANOMALY"`
        - `isInstantaneous` (`radar-get-leaked-credential-checks-timeseries-group-by-compromised.response.200.result.meta.confidenceInfo.annotations.isInstantaneous`; boolean, required) — Whether event is a single point in time or a time range.
        - `linkedUrl` (`radar-get-leaked-credential-checks-timeseries-group-by-compromised.response.200.result.meta.confidenceInfo.annotations.linkedUrl`; string, required)
          - format: `uri`
        - `startDate` (`radar-get-leaked-credential-checks-timeseries-group-by-compromised.response.200.result.meta.confidenceInfo.annotations.startDate`; string, required)
          - format: `date-time`
        - `tags` (`radar-get-leaked-credential-checks-timeseries-group-by-compromised.response.200.result.meta.confidenceInfo.annotations.tags`; array of string, optional)
      - `level` (`radar-get-leaked-credential-checks-timeseries-group-by-compromised.response.200.result.meta.confidenceInfo.level`; integer, required) — Provides an indication of how much confidence Cloudflare has in the data.
    - `dateRange` (`radar-get-leaked-credential-checks-timeseries-group-by-compromised.response.200.result.meta.dateRange`; array of object, required)
      - `endTime` (`radar-get-leaked-credential-checks-timeseries-group-by-compromised.response.200.result.meta.dateRange.endTime`; string, required) — Adjusted end of date range.
        - format: `date-time` · example: `"2022-09-17T10:22:57.555Z"`
      - `startTime` (`radar-get-leaked-credential-checks-timeseries-group-by-compromised.response.200.result.meta.dateRange.startTime`; string, required) — Adjusted start of date range.
        - format: `date-time` · example: `"2022-09-16T10:22:57.555Z"`
    - `lastUpdated` (`radar-get-leaked-credential-checks-timeseries-group-by-compromised.response.200.result.meta.lastUpdated`; string, required) — Timestamp of the last dataset update.
      - format: `date-time`
    - `normalization` (`radar-get-leaked-credential-checks-timeseries-group-by-compromised.response.200.result.meta.normalization`; string, required) — Normalization method applied to the results. Refer to [Normalization methods](https://developers.cloudflare.com/radar/concepts/normalization/).
      - one of `"PERCENTAGE"`, `"MIN0_MAX"`, `"MIN_MAX"`, `"RAW_VALUES"`, `"PERCENTAGE_CHANGE"`, `"ROLLING_AVERAGE"`, `"OVERLAPPED_PERCENTAGE"`, `"RATIO"`
    - `units` (`radar-get-leaked-credential-checks-timeseries-group-by-compromised.response.200.result.meta.units`; array of object, required) — Measurement units for the results.
      - `name` (`radar-get-leaked-credential-checks-timeseries-group-by-compromised.response.200.result.meta.units.name`; string, required)
        - example: `"*"`
      - `value` (`radar-get-leaked-credential-checks-timeseries-group-by-compromised.response.200.result.meta.units.value`; string, required)
        - example: `"requests"`
  - `serie_0` (`radar-get-leaked-credential-checks-timeseries-group-by-compromised.response.200.result.serie_0`; object, required)
    - `CLEAN` (`radar-get-leaked-credential-checks-timeseries-group-by-compromised.response.200.result.serie_0.CLEAN`; array of string, required)
      - pattern: `^-?\d+(\.\d+)?$`
    - `COMPROMISED` (`radar-get-leaked-credential-checks-timeseries-group-by-compromised.response.200.result.serie_0.COMPROMISED`; array of string, required)
      - pattern: `^-?\d+(\.\d+)?$`
    - `timestamps` (`radar-get-leaked-credential-checks-timeseries-group-by-compromised.response.200.result.serie_0.timestamps`; array of string, required)
      - format: `date-time`
- `success` (`radar-get-leaked-credential-checks-timeseries-group-by-compromised.response.200.success`; boolean, required)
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

- `errors` (`radar-get-leaked-credential-checks-timeseries-group-by-compromised.response.400.errors`; array of object, required)
  - `message` (`radar-get-leaked-credential-checks-timeseries-group-by-compromised.response.400.errors.message`; string, required)
- `result` (`radar-get-leaked-credential-checks-timeseries-group-by-compromised.response.400.result`; object, required)
- `success` (`radar-get-leaked-credential-checks-timeseries-group-by-compromised.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/leaked-credentials/timeseries-groups/methods/compromised/index.md
