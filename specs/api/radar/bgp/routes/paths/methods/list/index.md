---
title: "Get tier-1 path segments for an AS"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get tier-1 path segments for an AS

Path: API Reference › Radar › BGP › Routes › Paths

`GET /radar/bgp/routes/paths/{asn}`

URL: `https://api.cloudflare.com/client/v4/radar/bgp/routes/paths/{asn}`

Retrieves the paths an AS uses to reach the tier-1 clique, derived from RouteViews RIB snapshots. Each entry is an ordered AS-path segment (from the queried AS toward a tier-1) with the number of observed paths and peers, and the collectors that observed it. By default segments are merged across all active collectors; pass "collector" to scope to one. The response also includes an "asnInfo" map (keyed by ASN) with the name and country for every ASN in the returned segments plus the queried ASN (best-effort; null when unavailable).

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `asn` (`radar-get-bgp-routes-paths.path.asn`; integer, required) — Single Autonomous System Number (ASN) as integer.
  - example: `174`

## Query parameters

- `ipVersion` (`radar-get-bgp-routes-paths.query.ipVersion`; string, optional) — Address family of the observed paths. Defaults to IPv4.
  - one of `"IPv4"`, `"IPv6"` · default: `"IPv4"` · example: `"IPv4"`
- `collector` (`radar-get-bgp-routes-paths.query.collector`; string, optional) — Scope to a single RouteViews collector (e.g. "route-views3"). Omit to merge across all active collectors (identical path segments are deduplicated, observation counts summed, and every contributing collector listed).
  - maxLength: `100` · example: `"route-views3"`
- `format` (`radar-get-bgp-routes-paths.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar bgp routes paths list \
    --asn <asn>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/bgp/routes/paths/$ASN \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const paths = await client.radar.bgp.routes.paths.list(174);

console.log(paths.asnInfo);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
paths = client.radar.bgp.routes.paths.list(
    asn=174,
)
print(paths.asn_info)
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
  paths, err := client.Radar.BGP.Routes.Paths.List(
    context.TODO(),
    int64(174),
    radar.BGPRoutePathListParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", paths.ASNInfo)
}

```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "asnInfo": {
      "13335": {
        "asn": 13335,
        "country": "US",
        "name": "Cloudflare"
      }
    },
    "collectors": [
      "string"
    ],
    "meta": {
      "dataTime": "2019-08-24T14:15:22Z",
      "effectiveCollector": "string",
      "queryTime": "2019-08-24T14:15:22Z",
      "stale": true
    },
    "paths": [
      {
        "collectors": [
          "string"
        ],
        "pathsCount": 0,
        "peersCount": 0,
        "segment": [
          0
        ]
      }
    ]
  },
  "success": true
}
```

- `result` (`radar-get-bgp-routes-paths.response.200.result`; object, required)
  - `asnInfo` (`radar-get-bgp-routes-paths.response.200.result.asnInfo`; map of object, required, nullable)
    - example: `{"13335":{"asn":13335,"country":"US","name":"Cloudflare"}}`
  - `collectors` (`radar-get-bgp-routes-paths.response.200.result.collectors`; array of string, required)
  - `meta` (`radar-get-bgp-routes-paths.response.200.result.meta`; object, required)
    - `dataTime` (`radar-get-bgp-routes-paths.response.200.result.meta.dataTime`; string, required, nullable) — Timestamp of the underlying RIB data.
      - format: `date-time`
    - `effectiveCollector` (`radar-get-bgp-routes-paths.response.200.result.meta.effectiveCollector`; string, required, nullable)
    - `queryTime` (`radar-get-bgp-routes-paths.response.200.result.meta.queryTime`; string, required, nullable) — Timestamp when the query was executed.
      - format: `date-time`
    - `stale` (`radar-get-bgp-routes-paths.response.200.result.meta.stale`; boolean, required)
  - `paths` (`radar-get-bgp-routes-paths.response.200.result.paths`; array of object, required)
    - `collectors` (`radar-get-bgp-routes-paths.response.200.result.paths.collectors`; array of string, required)
    - `pathsCount` (`radar-get-bgp-routes-paths.response.200.result.paths.pathsCount`; integer, required)
    - `peersCount` (`radar-get-bgp-routes-paths.response.200.result.paths.peersCount`; integer, required)
    - `segment` (`radar-get-bgp-routes-paths.response.200.result.paths.segment`; array of integer, required)
- `success` (`radar-get-bgp-routes-paths.response.200.success`; boolean, required)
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

- `errors` (`radar-get-bgp-routes-paths.response.400.errors`; array of object, required)
  - `message` (`radar-get-bgp-routes-paths.response.400.errors.message`; string, required)
- `result` (`radar-get-bgp-routes-paths.response.400.result`; object, required)
- `success` (`radar-get-bgp-routes-paths.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/bgp/routes/paths/methods/list/index.md
