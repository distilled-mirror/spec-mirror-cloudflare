---
title: "Get real-time BGP routes for a prefix"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get real-time BGP routes for a prefix

Path: API Reference › Radar › BGP › Routes

`GET /radar/bgp/routes/realtime`

URL: `https://api.cloudflare.com/client/v4/radar/bgp/routes/realtime`

Retrieves real-time BGP routes for a prefix, using public real-time data collectors (RouteViews and RIPE RIS).

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `prefix` (`radar-get-bgp-routes-realtime.query.prefix`; any of, optional)
  - example: `"1.1.1.0/24"`
  - any of the following: `string`, `string`
- `format` (`radar-get-bgp-routes-realtime.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar bgp routes realtime
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/bgp/routes/realtime \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.radar.bgp.routes.realtime();

console.log(response.meta);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.radar.bgp.routes.realtime()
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
  response, err := client.Radar.BGP.Routes.Realtime(context.TODO(), radar.BGPRouteRealtimeParams{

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
      "asn_info": [
        {
          "as_name": "string",
          "asn": 0,
          "country_code": "string",
          "org_id": "string",
          "org_name": "string"
        }
      ],
      "collectors": [
        {
          "collector": "string",
          "latest_realtime_ts": "string",
          "latest_rib_ts": "string",
          "latest_updates_ts": "string",
          "peers_count": 0,
          "peers_v4_count": 0,
          "peers_v6_count": 0
        }
      ],
      "data_time": "string",
      "prefix_origins": [
        {
          "origin": 0,
          "prefix": "string",
          "rpki_validation": "string",
          "total_peers": 0,
          "total_visible": 0,
          "visibility": 0
        }
      ],
      "query_time": "string"
    },
    "routes": [
      {
        "as_path": [
          0
        ],
        "collector": "string",
        "communities": [
          "string"
        ],
        "prefix": "string",
        "timestamp": "string"
      }
    ]
  },
  "success": true
}
```

- `result` (`radar-get-bgp-routes-realtime.response.200.result`; object, required)
  - `meta` (`radar-get-bgp-routes-realtime.response.200.result.meta`; object, required)
    - `asn_info` (`radar-get-bgp-routes-realtime.response.200.result.meta.asn_info`; array of object, required)
      - `as_name` (`radar-get-bgp-routes-realtime.response.200.result.meta.asn_info.as_name`; string, required) — Name of the autonomous system.
      - `asn` (`radar-get-bgp-routes-realtime.response.200.result.meta.asn_info.asn`; integer, required) — AS number.
      - `country_code` (`radar-get-bgp-routes-realtime.response.200.result.meta.asn_info.country_code`; string, required) — Alpha-2 code for the AS's registration country.
      - `org_id` (`radar-get-bgp-routes-realtime.response.200.result.meta.asn_info.org_id`; string, required) — Organization ID.
      - `org_name` (`radar-get-bgp-routes-realtime.response.200.result.meta.asn_info.org_name`; string, required) — Organization name.
    - `collectors` (`radar-get-bgp-routes-realtime.response.200.result.meta.collectors`; array of object, required)
      - `collector` (`radar-get-bgp-routes-realtime.response.200.result.meta.collectors.collector`; string, required) — Public route collector ID.
      - `latest_realtime_ts` (`radar-get-bgp-routes-realtime.response.200.result.meta.collectors.latest_realtime_ts`; string, required) — Latest real-time stream timestamp for this collector.
      - `latest_rib_ts` (`radar-get-bgp-routes-realtime.response.200.result.meta.collectors.latest_rib_ts`; string, required) — Latest RIB dump MRT file timestamp for this collector.
      - `latest_updates_ts` (`radar-get-bgp-routes-realtime.response.200.result.meta.collectors.latest_updates_ts`; string, required) — Latest BGP updates MRT file timestamp for this collector.
      - `peers_count` (`radar-get-bgp-routes-realtime.response.200.result.meta.collectors.peers_count`; integer, required) — Total number of collector peers used from this collector.
      - `peers_v4_count` (`radar-get-bgp-routes-realtime.response.200.result.meta.collectors.peers_v4_count`; integer, required) — Total number of collector peers used from this collector for IPv4 prefixes.
      - `peers_v6_count` (`radar-get-bgp-routes-realtime.response.200.result.meta.collectors.peers_v6_count`; integer, required) — Total number of collector peers used from this collector for IPv6 prefixes.
    - `data_time` (`radar-get-bgp-routes-realtime.response.200.result.meta.data_time`; string, required) — The most recent data timestamp for from the real-time sources.
    - `prefix_origins` (`radar-get-bgp-routes-realtime.response.200.result.meta.prefix_origins`; array of object, required)
      - `origin` (`radar-get-bgp-routes-realtime.response.200.result.meta.prefix_origins.origin`; integer, required) — Origin ASN.
      - `prefix` (`radar-get-bgp-routes-realtime.response.200.result.meta.prefix_origins.prefix`; string, required) — IP prefix of this query.
      - `rpki_validation` (`radar-get-bgp-routes-realtime.response.200.result.meta.prefix_origins.rpki_validation`; string, required) — Prefix-origin RPKI validation: valid, invalid, unknown.
      - `total_peers` (`radar-get-bgp-routes-realtime.response.200.result.meta.prefix_origins.total_peers`; integer, required) — Total number of peers.
      - `total_visible` (`radar-get-bgp-routes-realtime.response.200.result.meta.prefix_origins.total_visible`; integer, required) — Total number of peers seeing this prefix.
      - `visibility` (`radar-get-bgp-routes-realtime.response.200.result.meta.prefix_origins.visibility`; number, required) — Ratio of peers seeing this prefix to total number of peers.
    - `query_time` (`radar-get-bgp-routes-realtime.response.200.result.meta.query_time`; string, required) — The timestamp of this query.
  - `routes` (`radar-get-bgp-routes-realtime.response.200.result.routes`; array of object, required)
    - `as_path` (`radar-get-bgp-routes-realtime.response.200.result.routes.as_path`; array of integer, required) — AS-level path for this route, from collector to origin.
    - `collector` (`radar-get-bgp-routes-realtime.response.200.result.routes.collector`; string, required) — Public collector ID for this route.
    - `communities` (`radar-get-bgp-routes-realtime.response.200.result.routes.communities`; array of string, required) — BGP community values.
    - `prefix` (`radar-get-bgp-routes-realtime.response.200.result.routes.prefix`; string, required) — IP prefix of this query.
    - `timestamp` (`radar-get-bgp-routes-realtime.response.200.result.routes.timestamp`; string, required) — Latest timestamp of change for this route.
- `success` (`radar-get-bgp-routes-realtime.response.200.success`; boolean, required)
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

- `errors` (`radar-get-bgp-routes-realtime.response.400.errors`; array of object, required)
  - `message` (`radar-get-bgp-routes-realtime.response.400.errors.message`; string, required)
- `result` (`radar-get-bgp-routes-realtime.response.400.result`; object, required)
- `success` (`radar-get-bgp-routes-realtime.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/bgp/routes/methods/realtime/index.md
