---
title: "Get ASPA count time series"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get ASPA count time series

Path: API Reference › Radar › BGP › RPKI › ASPA

`GET /radar/bgp/rpki/aspa/timeseries`

URL: `https://api.cloudflare.com/client/v4/radar/bgp/rpki/aspa/timeseries`

Retrieves ASPA (Autonomous System Provider Authorization) object count over time. Supports filtering by RIR or location (country code) to generate multiple named series. If no RIR or location filter is specified, returns total count.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `dateStart` (`radar-get-bgp-rpki-aspa-timeseries.query.dateStart`; string, optional) — Start of the date range (inclusive). Alternative to `dateRange`; provide together with `dateEnd`.
  - format: `date-time` · example: `"2023-09-01T11:41:33.782Z"`
- `dateEnd` (`radar-get-bgp-rpki-aspa-timeseries.query.dateEnd`; string, optional) — End of the date range (inclusive). Alternative to `dateRange`; provide together with `dateStart`.
  - format: `date-time` · example: `"2023-09-01T11:41:33.782Z"`
- `name` (`radar-get-bgp-rpki-aspa-timeseries.query.name`; array of string, optional) — Array of names used to label the series in the response.
- `rir` (`radar-get-bgp-rpki-aspa-timeseries.query.rir`; array of string, optional) — Filter by Regional Internet Registry (RIR). Multiple RIRs generate multiple series.
  - example: `"RIPE_NCC"`
- `location` (`radar-get-bgp-rpki-aspa-timeseries.query.location`; array of string, optional) — Filters results by location. Specify a comma-separated list of alpha-2 location codes.
  - example: `"US"`
- `format` (`radar-get-bgp-rpki-aspa-timeseries.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar bgp rpki aspa timeseries
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/bgp/rpki/aspa/timeseries \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.radar.bgp.rpki.aspa.timeseries();

console.log(response.meta);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.radar.bgp.rpki.aspa.timeseries()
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
  response, err := client.Radar.BGP.RPKI.ASPA.Timeseries(context.TODO(), radar.BGPRPKIASPATimeseriesParams{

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

- `result` (`radar-get-bgp-rpki-aspa-timeseries.response.200.result`; object, required)
  - `meta` (`radar-get-bgp-rpki-aspa-timeseries.response.200.result.meta`; object, required)
    - `dataTime` (`radar-get-bgp-rpki-aspa-timeseries.response.200.result.meta.dataTime`; string, required) — Timestamp of the underlying data.
      - format: `date-time`
    - `queryTime` (`radar-get-bgp-rpki-aspa-timeseries.response.200.result.meta.queryTime`; string, required) — Timestamp when the query was executed.
      - format: `date-time`
  - `serie_0` (`radar-get-bgp-rpki-aspa-timeseries.response.200.result.serie_0`; object, required)
    - `timestamps` (`radar-get-bgp-rpki-aspa-timeseries.response.200.result.serie_0.timestamps`; array of string, required)
      - format: `date-time`
    - `values` (`radar-get-bgp-rpki-aspa-timeseries.response.200.result.serie_0.values`; array of string, required)
      - pattern: `^-?\d+(\.\d+)?$`
- `success` (`radar-get-bgp-rpki-aspa-timeseries.response.200.success`; boolean, required)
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

- `errors` (`radar-get-bgp-rpki-aspa-timeseries.response.400.errors`; array of object, required)
  - `message` (`radar-get-bgp-rpki-aspa-timeseries.response.400.errors.message`; string, required)
- `result` (`radar-get-bgp-rpki-aspa-timeseries.response.400.result`; object, required)
- `success` (`radar-get-bgp-rpki-aspa-timeseries.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/bgp/rpki/aspa/methods/timeseries/index.md
