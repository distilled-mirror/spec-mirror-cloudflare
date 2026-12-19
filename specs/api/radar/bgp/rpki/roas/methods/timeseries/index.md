---
title: "Get RPKI ROA deployment time series"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get RPKI ROA deployment time series

Path: API Reference › Radar › BGP › RPKI › ROAs

`GET /radar/bgp/rpki/roas/timeseries`

URL: `https://api.cloudflare.com/client/v4/radar/bgp/rpki/roas/timeseries`

Retrieves RPKI ROA (Route Origin Authorization) validation ratios over time. Returns the selected metric as a time series. Supports filtering by ASN or location (country code) — multiple values of the same filter type produce one series per value. If no ASN or location is specified, returns the global aggregate.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `dateStart` (`radar-get-bgp-rpki-roas-timeseries.query.dateStart`; string, optional) — Start of the date range (inclusive). Alternative to `dateRange`; provide together with `dateEnd`.
  - format: `date-time` · example: `"2023-09-01T11:41:33.782Z"`
- `dateEnd` (`radar-get-bgp-rpki-roas-timeseries.query.dateEnd`; string, optional) — End of the date range (inclusive). Alternative to `dateRange`; provide together with `dateStart`.
  - format: `date-time` · example: `"2023-09-01T11:41:33.782Z"`
- `metric` (`radar-get-bgp-rpki-roas-timeseries.query.metric`; string, optional) — Which RPKI ROA validation metric to return. validPfxsRatio = ratio of RPKI-valid prefixes (IPv4+IPv6 combined). validPfxsV4Ratio / validPfxsV6Ratio = same, split by IP version. validIpsRatio = ratio of RPKI-valid address space (IPv4 /24s + IPv6 /48s). validIpsV4Ratio / validIpsV6Ratio = same, split by IP version.
  - one of `"validPfxsRatio"`, `"validPfxsV4Ratio"`, `"validPfxsV6Ratio"`, `"validIpsRatio"`, `"validIpsV4Ratio"`, `"validIpsV6Ratio"` · default: `"validPfxsRatio"` · example: `"validPfxsRatio"`
- `asn` (`radar-get-bgp-rpki-roas-timeseries.query.asn`; array of string, optional) — Filters results by Autonomous System Number. Specify one or more ASNs. Multiple values generate one series per ASN.
  - example: `"13335"`
- `location` (`radar-get-bgp-rpki-roas-timeseries.query.location`; array of string, optional) — Filters results by location. Specify a comma-separated list of alpha-2 location codes.
  - example: `"US"`
- `name` (`radar-get-bgp-rpki-roas-timeseries.query.name`; array of string, optional) — Array of names used to label the series in the response.
- `format` (`radar-get-bgp-rpki-roas-timeseries.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar bgp rpki roas timeseries
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/bgp/rpki/roas/timeseries \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.radar.bgp.rpki.roas.timeseries();

console.log(response.meta);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.radar.bgp.rpki.roas.timeseries()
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
  response, err := client.Radar.BGP.RPKI.Roas.Timeseries(context.TODO(), radar.BGPRPKIRoaTimeseriesParams{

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
      "dataTime": "2019-08-24T14:15:22Z",
      "queryTime": "2019-08-24T14:15:22Z"
    },
    "serie_0": {
      "timestamps": [
        "2019-08-24T14:15:22Z"
      ],
      "values": [
        "10"
      ]
    }
  },
  "success": true
}
```

- `result` (`radar-get-bgp-rpki-roas-timeseries.response.200.result`; object, required)
  - `meta` (`radar-get-bgp-rpki-roas-timeseries.response.200.result.meta`; object, required)
    - `dataTime` (`radar-get-bgp-rpki-roas-timeseries.response.200.result.meta.dataTime`; string, required) — Timestamp of the underlying data.
      - format: `date-time`
    - `queryTime` (`radar-get-bgp-rpki-roas-timeseries.response.200.result.meta.queryTime`; string, required) — Timestamp when the query was executed.
      - format: `date-time`
  - `serie_0` (`radar-get-bgp-rpki-roas-timeseries.response.200.result.serie_0`; object, required)
    - `timestamps` (`radar-get-bgp-rpki-roas-timeseries.response.200.result.serie_0.timestamps`; array of string, required)
      - format: `date-time`
    - `values` (`radar-get-bgp-rpki-roas-timeseries.response.200.result.serie_0.values`; array of string, required)
      - pattern: `^-?\d+(\.\d+)?$`
- `success` (`radar-get-bgp-rpki-roas-timeseries.response.200.success`; boolean, required)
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

- `errors` (`radar-get-bgp-rpki-roas-timeseries.response.400.errors`; array of object, required)
  - `message` (`radar-get-bgp-rpki-roas-timeseries.response.400.errors.message`; string, required)
- `result` (`radar-get-bgp-rpki-roas-timeseries.response.400.result`; object, required)
- `success` (`radar-get-bgp-rpki-roas-timeseries.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/bgp/rpki/roas/methods/timeseries/index.md
