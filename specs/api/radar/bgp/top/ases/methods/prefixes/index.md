---
title: "Get top ASes by prefix count"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get top ASes by prefix count

Path: API Reference › Radar › BGP › Top › Ases

`GET /radar/bgp/top/ases/prefixes`

URL: `https://api.cloudflare.com/client/v4/radar/bgp/top/ases/prefixes`

Retrieves the full list of autonomous systems on the global routing table ordered by announced prefixes count. The data comes from public BGP MRT data archives and updates every 2 hours.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `country` (`radar-get-bgp-top-asns-by-prefixes.query.country`; string, optional) — Alpha-2 country code.
  - example: `"NZ"`
- `limit` (`radar-get-bgp-top-asns-by-prefixes.query.limit`; integer, optional) — Maximum number of ASes to return.
  - example: `10`
- `format` (`radar-get-bgp-top-asns-by-prefixes.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar bgp top ases prefixes
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/bgp/top/ases/prefixes \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.radar.bgp.top.ases.prefixes();

console.log(response.asns);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.radar.bgp.top.ases.prefixes()
print(response.asns)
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
  response, err := client.Radar.BGP.Top.Ases.Prefixes(context.TODO(), radar.BGPTopAsePrefixesParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ASNs)
}

```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "asns": [
      {
        "asn": 0,
        "country": "string",
        "name": "string",
        "pfxs_count": 0
      }
    ],
    "meta": {
      "data_time": "string",
      "query_time": "string",
      "total_peers": 0
    }
  },
  "success": true
}
```

- `result` (`radar-get-bgp-top-asns-by-prefixes.response.200.result`; object, required)
  - `asns` (`radar-get-bgp-top-asns-by-prefixes.response.200.result.asns`; array of object, required)
    - `asn` (`radar-get-bgp-top-asns-by-prefixes.response.200.result.asns.asn`; integer, required)
    - `country` (`radar-get-bgp-top-asns-by-prefixes.response.200.result.asns.country`; string, required)
    - `name` (`radar-get-bgp-top-asns-by-prefixes.response.200.result.asns.name`; string, required)
    - `pfxs_count` (`radar-get-bgp-top-asns-by-prefixes.response.200.result.asns.pfxs_count`; integer, required)
  - `meta` (`radar-get-bgp-top-asns-by-prefixes.response.200.result.meta`; object, required)
    - `data_time` (`radar-get-bgp-top-asns-by-prefixes.response.200.result.meta.data_time`; string, required)
    - `query_time` (`radar-get-bgp-top-asns-by-prefixes.response.200.result.meta.query_time`; string, required)
    - `total_peers` (`radar-get-bgp-top-asns-by-prefixes.response.200.result.meta.total_peers`; integer, required)
- `success` (`radar-get-bgp-top-asns-by-prefixes.response.200.success`; boolean, required)
  - example: `true`

### 404

Not found.

#### Example

```json
{
  "error": "Not Found."
}
```

- `error` (`radar-get-bgp-top-asns-by-prefixes.response.404.error`; string, required)
  - example: `"Not Found."`


Source: https://docs.cf-api-docs.workers.dev/api/radar/bgp/top/ases/methods/prefixes/index.md
