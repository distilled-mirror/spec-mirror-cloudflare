---
title: "Get upstream composition time series for an AS"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get upstream composition time series for an AS

Path: API Reference › Radar › BGP › Routes › Upstreams

`GET /radar/bgp/routes/upstreams/{asn}/timeseries`

URL: `https://api.cloudflare.com/client/v4/radar/bgp/routes/upstreams/{asn}/timeseries`

Retrieves the share of an AS’s observed paths carried by each direct upstream over time, derived from RouteViews RIB snapshots across all collectors (the combined product). Each upstream ASN is returned as its own series of shares (0–1); the least-significant upstreams beyond the requested limit are grouped into an "OTHER" series. Series share a common set of timestamps.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `asn` (`radar-get-bgp-routes-upstreams-timeseries.path.asn`; integer, required) — Single Autonomous System Number (ASN) as integer.
  - example: `174`

## Query parameters

- `ipVersion` (`radar-get-bgp-routes-upstreams-timeseries.query.ipVersion`; string, optional) — Address family of the observed paths. Defaults to IPv4.
  - one of `"IPv4"`, `"IPv6"` · default: `"IPv4"` · example: `"IPv4"`
- `dateStart` (`radar-get-bgp-routes-upstreams-timeseries.query.dateStart`; string, optional) — Start of the date range (inclusive). Alternative to `dateRange`; provide together with `dateEnd`.
  - format: `date-time` · example: `"2023-09-01T11:41:33.782Z"`
- `dateEnd` (`radar-get-bgp-routes-upstreams-timeseries.query.dateEnd`; string, optional) — End of the date range (inclusive). Alternative to `dateRange`; provide together with `dateStart`.
  - format: `date-time` · example: `"2023-09-01T11:41:33.782Z"`
- `limit` (`radar-get-bgp-routes-upstreams-timeseries.query.limit`; integer, optional) — Number of upstream ASNs to return as separate series, ranked by the first bucket. Remaining upstreams are grouped into an "OTHER" series. Defaults to 5.
  - example: `5`
- `format` (`radar-get-bgp-routes-upstreams-timeseries.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar bgp routes upstreams timeseries <asn>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/bgp/routes/upstreams/$ASN/timeseries \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.radar.bgp.routes.upstreams.timeseries(174);

console.log(response.meta);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.radar.bgp.routes.upstreams.timeseries(
    asn=174,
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
  response, err := client.Radar.BGP.Routes.Upstreams.Timeseries(
    context.TODO(),
    int64(174),
    radar.BGPRouteUpstreamTimeseriesParams{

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
      "dataTime": "2019-08-24T14:15:22Z",
      "effectiveCollector": "string",
      "queryTime": "2019-08-24T14:15:22Z",
      "stale": true
    },
    "serie_0": {
      "174": [
        "0.7",
        "0.6"
      ],
      "OTHER": [
        "0.1",
        "0.4"
      ],
      "timestamps": [
        "2026-06-01T00:00:00Z",
        "2026-06-01T00:15:00Z"
      ]
    }
  },
  "success": true
}
```

- `result` (`radar-get-bgp-routes-upstreams-timeseries.response.200.result`; object, required)
  - `meta` (`radar-get-bgp-routes-upstreams-timeseries.response.200.result.meta`; object, required)
    - `dataTime` (`radar-get-bgp-routes-upstreams-timeseries.response.200.result.meta.dataTime`; string, required, nullable) — Timestamp of the underlying RIB data.
      - format: `date-time`
    - `effectiveCollector` (`radar-get-bgp-routes-upstreams-timeseries.response.200.result.meta.effectiveCollector`; string, required, nullable)
    - `queryTime` (`radar-get-bgp-routes-upstreams-timeseries.response.200.result.meta.queryTime`; string, required, nullable) — Timestamp when the query was executed.
      - format: `date-time`
    - `stale` (`radar-get-bgp-routes-upstreams-timeseries.response.200.result.meta.stale`; boolean, required)
  - `serie_0` (`radar-get-bgp-routes-upstreams-timeseries.response.200.result.serie_0`; object, required)
    - example: `{"174":["0.7","0.6"],"OTHER":["0.1","0.4"],"timestamps":["2026-06-01T00:00:00Z","2026-06-01T00:15:00Z"]}`
    - `timestamps` (`radar-get-bgp-routes-upstreams-timeseries.response.200.result.serie_0.timestamps`; array of string, required)
      - format: `date-time`
- `success` (`radar-get-bgp-routes-upstreams-timeseries.response.200.success`; boolean, required)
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

- `errors` (`radar-get-bgp-routes-upstreams-timeseries.response.400.errors`; array of object, required)
  - `message` (`radar-get-bgp-routes-upstreams-timeseries.response.400.errors.message`; string, required)
- `result` (`radar-get-bgp-routes-upstreams-timeseries.response.400.result`; object, required)
- `success` (`radar-get-bgp-routes-upstreams-timeseries.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/bgp/routes/upstreams/methods/timeseries/index.md
