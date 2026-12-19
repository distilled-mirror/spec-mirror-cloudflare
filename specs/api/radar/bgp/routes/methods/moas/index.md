---
title: "Get Multi-Origin AS (MOAS) prefixes"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Multi-Origin AS (MOAS) prefixes

Path: API Reference › Radar › BGP › Routes

`GET /radar/bgp/routes/moas`

URL: `https://api.cloudflare.com/client/v4/radar/bgp/routes/moas`

Retrieves all Multi-Origin AS (MOAS) prefixes in the global routing tables.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `origin` (`radar-get-bgp-pfx2as-moas.query.origin`; integer, optional) — Lookup MOASes originated by the given ASN.
- `prefix` (`radar-get-bgp-pfx2as-moas.query.prefix`; any of, optional)
  - example: `"1.1.1.0/24"`
  - any of the following: `string`, `string`
- `invalid_only` (`radar-get-bgp-pfx2as-moas.query.invalid_only`; boolean, optional) — Lookup only RPKI invalid MOASes.
- `format` (`radar-get-bgp-pfx2as-moas.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar bgp routes moas
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/bgp/routes/moas \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.radar.bgp.routes.moas();

console.log(response.meta);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.radar.bgp.routes.moas()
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
  response, err := client.Radar.BGP.Routes.Moas(context.TODO(), radar.BGPRouteMoasParams{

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
    "moas": [
      {
        "origins": [
          {
            "origin": 0,
            "peer_count": 0,
            "rpki_validation": "string"
          }
        ],
        "prefix": "string"
      }
    ]
  },
  "success": true
}
```

- `result` (`radar-get-bgp-pfx2as-moas.response.200.result`; object, required)
  - `meta` (`radar-get-bgp-pfx2as-moas.response.200.result.meta`; object, required)
    - `data_time` (`radar-get-bgp-pfx2as-moas.response.200.result.meta.data_time`; string, required)
    - `query_time` (`radar-get-bgp-pfx2as-moas.response.200.result.meta.query_time`; string, required)
    - `total_peers` (`radar-get-bgp-pfx2as-moas.response.200.result.meta.total_peers`; integer, required)
  - `moas` (`radar-get-bgp-pfx2as-moas.response.200.result.moas`; array of object, required)
    - `origins` (`radar-get-bgp-pfx2as-moas.response.200.result.moas.origins`; array of object, required)
      - `origin` (`radar-get-bgp-pfx2as-moas.response.200.result.moas.origins.origin`; integer, required)
      - `peer_count` (`radar-get-bgp-pfx2as-moas.response.200.result.moas.origins.peer_count`; integer, required)
      - `rpki_validation` (`radar-get-bgp-pfx2as-moas.response.200.result.moas.origins.rpki_validation`; string, required)
    - `prefix` (`radar-get-bgp-pfx2as-moas.response.200.result.moas.prefix`; string, required)
- `success` (`radar-get-bgp-pfx2as-moas.response.200.success`; boolean, required)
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

- `errors` (`radar-get-bgp-pfx2as-moas.response.400.errors`; array of object, required)
  - `message` (`radar-get-bgp-pfx2as-moas.response.400.errors.message`; string, required)
- `result` (`radar-get-bgp-pfx2as-moas.response.400.result`; object, required)
- `success` (`radar-get-bgp-pfx2as-moas.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/bgp/routes/methods/moas/index.md
