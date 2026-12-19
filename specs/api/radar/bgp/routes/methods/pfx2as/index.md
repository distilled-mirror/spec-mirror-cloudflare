---
title: "Get prefix-to-ASN mapping"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get prefix-to-ASN mapping

Path: API Reference › Radar › BGP › Routes

`GET /radar/bgp/routes/pfx2as`

URL: `https://api.cloudflare.com/client/v4/radar/bgp/routes/pfx2as`

Retrieves the prefix-to-ASN mapping from global routing tables.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `prefix` (`radar-get-bgp-pfx2as.query.prefix`; any of, optional)
  - example: `"1.1.1.0/24"`
  - any of the following: `string`, `string`
- `origin` (`radar-get-bgp-pfx2as.query.origin`; integer, optional) — Lookup prefixes originated by the given ASN.
- `rpkiStatus` (`radar-get-bgp-pfx2as.query.rpkiStatus`; string, optional) — Return only results with matching rpki status: valid, invalid or unknown.
  - one of `"VALID"`, `"INVALID"`, `"UNKNOWN"` · example: `"INVALID"`
- `longestPrefixMatch` (`radar-get-bgp-pfx2as.query.longestPrefixMatch`; boolean, optional) — Return only results with the longest prefix match for the given prefix. For example, specify a /32 prefix to lookup the origin ASN for an IPv4 address.
  - example: `true`
- `format` (`radar-get-bgp-pfx2as.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar bgp routes pfx2as
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/bgp/routes/pfx2as \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.radar.bgp.routes.pfx2as();

console.log(response.meta);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.radar.bgp.routes.pfx2as()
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
  response, err := client.Radar.BGP.Routes.Pfx2as(context.TODO(), radar.BGPRoutePfx2asParams{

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
    "prefix_origins": [
      {
        "origin": 0,
        "peer_count": 0,
        "prefix": "string",
        "rpki_validation": "string"
      }
    ]
  },
  "success": true
}
```

- `result` (`radar-get-bgp-pfx2as.response.200.result`; object, required)
  - `meta` (`radar-get-bgp-pfx2as.response.200.result.meta`; object, required)
    - `data_time` (`radar-get-bgp-pfx2as.response.200.result.meta.data_time`; string, required)
    - `query_time` (`radar-get-bgp-pfx2as.response.200.result.meta.query_time`; string, required)
    - `total_peers` (`radar-get-bgp-pfx2as.response.200.result.meta.total_peers`; integer, required)
  - `prefix_origins` (`radar-get-bgp-pfx2as.response.200.result.prefix_origins`; array of object, required)
    - `origin` (`radar-get-bgp-pfx2as.response.200.result.prefix_origins.origin`; integer, required)
    - `peer_count` (`radar-get-bgp-pfx2as.response.200.result.prefix_origins.peer_count`; integer, required)
    - `prefix` (`radar-get-bgp-pfx2as.response.200.result.prefix_origins.prefix`; string, required)
    - `rpki_validation` (`radar-get-bgp-pfx2as.response.200.result.prefix_origins.rpki_validation`; string, required)
- `success` (`radar-get-bgp-pfx2as.response.200.success`; boolean, required)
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

- `errors` (`radar-get-bgp-pfx2as.response.400.errors`; array of object, required)
  - `message` (`radar-get-bgp-pfx2as.response.400.errors.message`; string, required)
- `result` (`radar-get-bgp-pfx2as.response.400.result`; object, required)
- `success` (`radar-get-bgp-pfx2as.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/bgp/routes/methods/pfx2as/index.md
