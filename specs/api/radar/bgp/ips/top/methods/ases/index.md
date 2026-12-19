---
title: "Get top ASes by announced IP space"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get top ASes by announced IP space

Path: API Reference › Radar › BGP › IPs › Top

`GET /radar/bgp/ips/top/ases`

URL: `https://api.cloudflare.com/client/v4/radar/bgp/ips/top/ases`

Returns the top-N autonomous systems by announced IP space at the nearest 8-hour RIB boundary at or before the requested date. The snapped boundary is returned as `anchor_ts`.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `date` (`radar-get-bgp-ips-top-ases.query.date`; string, optional) — Filters results by the specified datetime (ISO 8601).
  - format: `date-time` · example: `"2024-09-19T00:00:00Z"`
- `limit` (`radar-get-bgp-ips-top-ases.query.limit`; integer, optional) — Limits the number of objects returned in the response.
  - maximum: `50` · minimum: `1` · default: `5` · example: `5`
- `metric` (`radar-get-bgp-ips-top-ases.query.metric`; string, optional) — Ranking metric: IPv4 /24 count or IPv6 /48 count.
  - one of `"v4_24s"`, `"v6_48s"` · example: `"v4_24s"`
- `country` (`radar-get-bgp-ips-top-ases.query.country`; string, optional) — Optional ISO 3166-1 alpha-2 country filter. Omit for global top-N.
  - maxLength: `2` · minLength: `2` · example: `"US"`
- `format` (`radar-get-bgp-ips-top-ases.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar bgp ips top ases
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/bgp/ips/top/ases \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.radar.bgp.ips.top.ases();

console.log(response.anchorTs);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.radar.bgp.ips.top.ases()
print(response.anchor_ts)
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
  response, err := client.Radar.BGP.IPs.Top.Ases(context.TODO(), radar.BGPIPTopAsesParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.AnchorTs)
}

```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "anchorTs": "2026-04-18T16:00:00.000Z",
    "asns": [
      {
        "asn": 749,
        "v4_24s": 875649,
        "v6_48s": 0
      }
    ],
    "country": "US",
    "metric": "v4_24s"
  },
  "success": true
}
```

- `result` (`radar-get-bgp-ips-top-ases.response.200.result`; object, required)
  - `anchorTs` (`radar-get-bgp-ips-top-ases.response.200.result.anchorTs`; string, required)
    - format: `date-time` · example: `"2026-04-18T16:00:00.000Z"`
  - `asns` (`radar-get-bgp-ips-top-ases.response.200.result.asns`; array of object, required)
    - `asn` (`radar-get-bgp-ips-top-ases.response.200.result.asns.asn`; integer, required)
      - example: `749`
    - `v4_24s` (`radar-get-bgp-ips-top-ases.response.200.result.asns.v4_24s`; integer, required)
      - example: `875649`
    - `v6_48s` (`radar-get-bgp-ips-top-ases.response.200.result.asns.v6_48s`; integer, required)
      - example: `0`
  - `country` (`radar-get-bgp-ips-top-ases.response.200.result.country`; string, required, nullable)
    - example: `"US"`
  - `metric` (`radar-get-bgp-ips-top-ases.response.200.result.metric`; string, required)
    - example: `"v4_24s"`
- `success` (`radar-get-bgp-ips-top-ases.response.200.success`; boolean, required)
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

- `errors` (`radar-get-bgp-ips-top-ases.response.400.errors`; array of object, required)
  - `message` (`radar-get-bgp-ips-top-ases.response.400.errors.message`; string, required)
- `result` (`radar-get-bgp-ips-top-ases.response.400.result`; object, required)
- `success` (`radar-get-bgp-ips-top-ases.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/bgp/ips/top/methods/ases/index.md
