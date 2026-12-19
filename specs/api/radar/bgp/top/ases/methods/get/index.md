---
title: "Get top ASes by BGP updates"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get top ASes by BGP updates

Path: API Reference › Radar › BGP › Top › Ases

`GET /radar/bgp/top/ases`

URL: `https://api.cloudflare.com/client/v4/radar/bgp/top/ases`

Retrieves the top autonomous systems by BGP updates (announcements only).

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `limit` (`radar-get-bgp-top-ases.query.limit`; integer, optional) — Limits the number of objects returned in the response.
  - minimum: `0` · default: `5` · example: `5`
- `name` (`radar-get-bgp-top-ases.query.name`; array of string, optional) — Array of names used to label the series in the response.
- `dateRange` (`radar-get-bgp-top-ases.query.dateRange`; array of string, optional) — Filters results by relative date range ending at the current time, with each value producing a separate series. Use `<n>d` for days (up to `364d`) or `<n>w` for weeks (up to `52w`). Append `control` to request the equivalent previous period for comparison: the comparison window is shifted back by the current window's length rounded up to a whole number of weeks, so it keeps the same weekday alignment and does not overlap the current window (e.g. `7dcontrol` covers days -14 to -7, `10dcontrol` covers days -24 to -14). For example, pass `7d` and `7dcontrol` to compare this week with the previous week. All series must resolve to the same duration as the main series; relative ranges (including `control`) satisfy this automatically. Use this parameter or set specific start and end dates (`dateStart` and `dateEnd` parameters).
  - example: `"7d"`
- `dateStart` (`radar-get-bgp-top-ases.query.dateStart`; array of string, optional) — Start of the date range. Alternative to `dateRange`; provide together with `dateEnd`. When requesting comparison series, every series must resolve to the same duration as the main series. Each `dateStart`/`dateEnd` is floored to the nearest 15 minutes before evaluation, so windows whose durations match only before alignment may be rejected.
  - example: `"2023-09-01T11:41:33.782Z"`
- `dateEnd` (`radar-get-bgp-top-ases.query.dateEnd`; array of string, optional) — End of the date range (inclusive). Alternative to `dateRange`; provide together with `dateStart`. When requesting comparison series, every series must resolve to the same duration as the main series. Each `dateStart`/`dateEnd` is floored to the nearest 15 minutes before evaluation, so windows whose durations match only before alignment may be rejected.
  - example: `"2023-09-01T11:41:33.782Z"`
- `asn` (`radar-get-bgp-top-ases.query.asn`; array of string, optional) — Filters results by Autonomous System. Specify one or more Autonomous System Numbers (ASNs) as a comma-separated list. Prefix with `-` to exclude ASNs from results. For example, `-174, 3356` excludes results from AS174, but includes results from AS3356.
  - example: `"15169"`
- `prefix` (`radar-get-bgp-top-ases.query.prefix`; array\<any of\>, optional) — Filters results by BGP network prefix.
  - example: `"1.1.1.0/24"`
  - any of the following: `string`, `string`
- `updateType` (`radar-get-bgp-top-ases.query.updateType`; array of string, optional) — Filters results by BGP update type.
  - example: `"ANNOUNCEMENT"`
- `format` (`radar-get-bgp-top-ases.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar bgp top ases get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/bgp/top/ases \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const ase = await client.radar.bgp.top.ases.get();

console.log(ase.meta);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
ase = client.radar.bgp.top.ases.get()
print(ase.meta)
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
  ase, err := client.Radar.BGP.Top.Ases.Get(context.TODO(), radar.BGPTopAseGetParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", ase.Meta)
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
      "dateRange": [
        {
          "endTime": "2022-09-17T10:22:57.555Z",
          "startTime": "2022-09-16T10:22:57.555Z"
        }
      ]
    },
    "top_0": [
      {
        "ASName": "Apple-Engineering",
        "asn": 714,
        "value": "0.73996"
      }
    ]
  },
  "success": true
}
```

- `result` (`radar-get-bgp-top-ases.response.200.result`; object, required)
  - `meta` (`radar-get-bgp-top-ases.response.200.result.meta`; object, required)
    - `dateRange` (`radar-get-bgp-top-ases.response.200.result.meta.dateRange`; array of object, required)
      - `endTime` (`radar-get-bgp-top-ases.response.200.result.meta.dateRange.endTime`; string, required) — Adjusted end of date range.
        - format: `date-time` · example: `"2022-09-17T10:22:57.555Z"`
      - `startTime` (`radar-get-bgp-top-ases.response.200.result.meta.dateRange.startTime`; string, required) — Adjusted start of date range.
        - format: `date-time` · example: `"2022-09-16T10:22:57.555Z"`
  - `top_0` (`radar-get-bgp-top-ases.response.200.result.top_0`; array of object, required)
    - `ASName` (`radar-get-bgp-top-ases.response.200.result.top_0.ASName`; string, required)
      - example: `"Apple-Engineering"`
    - `asn` (`radar-get-bgp-top-ases.response.200.result.top_0.asn`; integer, required)
      - example: `714`
    - `value` (`radar-get-bgp-top-ases.response.200.result.top_0.value`; string, required) — Percentage of updates by this AS out of the total updates by all autonomous systems.
      - example: `"0.73996"`
- `success` (`radar-get-bgp-top-ases.response.200.success`; boolean, required)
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

- `errors` (`radar-get-bgp-top-ases.response.400.errors`; array of object, required)
  - `message` (`radar-get-bgp-top-ases.response.400.errors.message`; string, required)
- `result` (`radar-get-bgp-top-ases.response.400.result`; object, required)
- `success` (`radar-get-bgp-top-ases.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/bgp/top/ases/methods/get/index.md
