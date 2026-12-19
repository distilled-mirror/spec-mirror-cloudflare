---
title: "Get BGP routing table stats "
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get BGP routing table stats

Path: API Reference › Radar › BGP › Routes

`GET /radar/bgp/routes/stats`

URL: `https://api.cloudflare.com/client/v4/radar/bgp/routes/stats`

Retrieves the BGP routing table stats.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `asn` (`radar-get-bgp-routes-stats.query.asn`; integer, optional) — Filters results by Autonomous System. Specify a single Autonomous System Number (ASN) as integer.
  - example: `174`
- `location` (`radar-get-bgp-routes-stats.query.location`; string, optional) — Filters results by location. Specify an alpha-2 location code.
  - maxLength: `2` · minLength: `2` · example: `"US"`
- `format` (`radar-get-bgp-routes-stats.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar bgp routes stats
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/bgp/routes/stats \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.radar.bgp.routes.stats();

console.log(response.meta);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.radar.bgp.routes.stats()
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
  response, err := client.Radar.BGP.Routes.Stats(context.TODO(), radar.BGPRouteStatsParams{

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
      "data_time": "string",
      "query_time": "string",
      "total_peers": 0
    },
    "stats": {
      "distinct_origins": 0,
      "distinct_origins_ipv4": 0,
      "distinct_origins_ipv6": 0,
      "distinct_prefixes": 0,
      "distinct_prefixes_ipv4": 0,
      "distinct_prefixes_ipv6": 0,
      "routes_invalid": 0,
      "routes_invalid_ipv4": 0,
      "routes_invalid_ipv6": 0,
      "routes_total": 0,
      "routes_total_ipv4": 0,
      "routes_total_ipv6": 0,
      "routes_unknown": 0,
      "routes_unknown_ipv4": 0,
      "routes_unknown_ipv6": 0,
      "routes_valid": 0,
      "routes_valid_ipv4": 0,
      "routes_valid_ipv6": 0
    }
  },
  "success": true
}
```

- `result` (`radar-get-bgp-routes-stats.response.200.result`; object, required)
  - `meta` (`radar-get-bgp-routes-stats.response.200.result.meta`; object, required)
    - `data_time` (`radar-get-bgp-routes-stats.response.200.result.meta.data_time`; string, required)
    - `query_time` (`radar-get-bgp-routes-stats.response.200.result.meta.query_time`; string, required)
    - `total_peers` (`radar-get-bgp-routes-stats.response.200.result.meta.total_peers`; integer, required)
  - `stats` (`radar-get-bgp-routes-stats.response.200.result.stats`; object, required)
    - `distinct_origins` (`radar-get-bgp-routes-stats.response.200.result.stats.distinct_origins`; integer, required)
    - `distinct_origins_ipv4` (`radar-get-bgp-routes-stats.response.200.result.stats.distinct_origins_ipv4`; integer, required)
    - `distinct_origins_ipv6` (`radar-get-bgp-routes-stats.response.200.result.stats.distinct_origins_ipv6`; integer, required)
    - `distinct_prefixes` (`radar-get-bgp-routes-stats.response.200.result.stats.distinct_prefixes`; integer, required)
    - `distinct_prefixes_ipv4` (`radar-get-bgp-routes-stats.response.200.result.stats.distinct_prefixes_ipv4`; integer, required)
    - `distinct_prefixes_ipv6` (`radar-get-bgp-routes-stats.response.200.result.stats.distinct_prefixes_ipv6`; integer, required)
    - `routes_invalid` (`radar-get-bgp-routes-stats.response.200.result.stats.routes_invalid`; integer, required)
    - `routes_invalid_ipv4` (`radar-get-bgp-routes-stats.response.200.result.stats.routes_invalid_ipv4`; integer, required)
    - `routes_invalid_ipv6` (`radar-get-bgp-routes-stats.response.200.result.stats.routes_invalid_ipv6`; integer, required)
    - `routes_total` (`radar-get-bgp-routes-stats.response.200.result.stats.routes_total`; integer, required)
    - `routes_total_ipv4` (`radar-get-bgp-routes-stats.response.200.result.stats.routes_total_ipv4`; integer, required)
    - `routes_total_ipv6` (`radar-get-bgp-routes-stats.response.200.result.stats.routes_total_ipv6`; integer, required)
    - `routes_unknown` (`radar-get-bgp-routes-stats.response.200.result.stats.routes_unknown`; integer, required)
    - `routes_unknown_ipv4` (`radar-get-bgp-routes-stats.response.200.result.stats.routes_unknown_ipv4`; integer, required)
    - `routes_unknown_ipv6` (`radar-get-bgp-routes-stats.response.200.result.stats.routes_unknown_ipv6`; integer, required)
    - `routes_valid` (`radar-get-bgp-routes-stats.response.200.result.stats.routes_valid`; integer, required)
    - `routes_valid_ipv4` (`radar-get-bgp-routes-stats.response.200.result.stats.routes_valid_ipv4`; integer, required)
    - `routes_valid_ipv6` (`radar-get-bgp-routes-stats.response.200.result.stats.routes_valid_ipv6`; integer, required)
- `success` (`radar-get-bgp-routes-stats.response.200.success`; boolean, required)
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

- `errors` (`radar-get-bgp-routes-stats.response.400.errors`; array of object, required)
  - `message` (`radar-get-bgp-routes-stats.response.400.errors.message`; string, required)
- `result` (`radar-get-bgp-routes-stats.response.400.result`; object, required)
- `success` (`radar-get-bgp-routes-stats.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/bgp/routes/methods/stats/index.md
