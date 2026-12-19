---
title: "List ASes from global routing tables"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List ASes from global routing tables

Path: API Reference › Radar › BGP › Routes

`GET /radar/bgp/routes/ases`

URL: `https://api.cloudflare.com/client/v4/radar/bgp/routes/ases`

Retrieves all ASes in the current global routing tables with routing statistics.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `location` (`radar-get-bgp-routes-asns.query.location`; string, optional) — Filters results by location. Specify an alpha-2 location code.
  - maxLength: `2` · minLength: `2` · example: `"US"`
- `limit` (`radar-get-bgp-routes-asns.query.limit`; integer, optional) — Limits the number of objects returned in the response.
  - minimum: `0` · default: `5` · example: `5`
- `sortBy` (`radar-get-bgp-routes-asns.query.sortBy`; string, optional) — Sorts results by the specified field.
  - one of `"cone"`, `"pfxs"`, `"ipv4"`, `"ipv6"`, `"rpki_valid"`, `"rpki_invalid"`, `"rpki_unknown"` · example: `"ipv4"`
- `sortOrder` (`radar-get-bgp-routes-asns.query.sortOrder`; string, optional) — Sort order.
  - one of `"ASC"`, `"DESC"` · example: `"DESC"`
- `format` (`radar-get-bgp-routes-asns.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar bgp routes ases
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/bgp/routes/ases \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.radar.bgp.routes.ases();

console.log(response.asns);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.radar.bgp.routes.ases()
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
  response, err := client.Radar.BGP.Routes.Ases(context.TODO(), radar.BGPRouteAsesParams{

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
        "coneSize": 0,
        "country": "US",
        "ipv4Count": 0,
        "ipv6Count": "1.21e24",
        "name": "string",
        "pfxsCount": 0,
        "rpkiInvalid": 0,
        "rpkiUnknown": 0,
        "rpkiValid": 0
      }
    ],
    "meta": {
      "dataTime": "2024-06-03T14:00:00",
      "queryTime": "2024-06-03T14:00:00",
      "totalPeers": 0
    }
  },
  "success": true
}
```

- `result` (`radar-get-bgp-routes-asns.response.200.result`; object, required)
  - `asns` (`radar-get-bgp-routes-asns.response.200.result.asns`; array of object, required)
    - `asn` (`radar-get-bgp-routes-asns.response.200.result.asns.asn`; integer, required)
    - `coneSize` (`radar-get-bgp-routes-asns.response.200.result.asns.coneSize`; integer, required) — AS's customer cone size.
    - `country` (`radar-get-bgp-routes-asns.response.200.result.asns.country`; string, required) — Alpha-2 code for the AS's registration country.
      - example: `"US"`
    - `ipv4Count` (`radar-get-bgp-routes-asns.response.200.result.asns.ipv4Count`; integer, required) — Number of IPv4 addresses originated by the AS.
    - `ipv6Count` (`radar-get-bgp-routes-asns.response.200.result.asns.ipv6Count`; string, required) — Number of IPv6 addresses originated by the AS.
      - example: `"1.21e24"`
    - `name` (`radar-get-bgp-routes-asns.response.200.result.asns.name`; string, required) — Name of the AS.
    - `pfxsCount` (`radar-get-bgp-routes-asns.response.200.result.asns.pfxsCount`; integer, required) — Number of total IP prefixes originated by the AS.
    - `rpkiInvalid` (`radar-get-bgp-routes-asns.response.200.result.asns.rpkiInvalid`; integer, required) — Number of RPKI invalid prefixes originated by the AS.
    - `rpkiUnknown` (`radar-get-bgp-routes-asns.response.200.result.asns.rpkiUnknown`; integer, required) — Number of RPKI unknown prefixes originated by the AS.
    - `rpkiValid` (`radar-get-bgp-routes-asns.response.200.result.asns.rpkiValid`; integer, required) — Number of RPKI valid prefixes originated by the AS.
  - `meta` (`radar-get-bgp-routes-asns.response.200.result.meta`; object, required)
    - `dataTime` (`radar-get-bgp-routes-asns.response.200.result.meta.dataTime`; string, required) — The timestamp of when the data is generated.
      - example: `"2024-06-03T14:00:00"`
    - `queryTime` (`radar-get-bgp-routes-asns.response.200.result.meta.queryTime`; string, required) — The timestamp of the query.
      - example: `"2024-06-03T14:00:00"`
    - `totalPeers` (`radar-get-bgp-routes-asns.response.200.result.meta.totalPeers`; integer, required) — Total number of route collector peers used to generate this data.
- `success` (`radar-get-bgp-routes-asns.response.200.success`; boolean, required)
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

- `errors` (`radar-get-bgp-routes-asns.response.400.errors`; array of object, required)
  - `message` (`radar-get-bgp-routes-asns.response.400.errors.message`; string, required)
- `result` (`radar-get-bgp-routes-asns.response.400.result`; object, required)
- `success` (`radar-get-bgp-routes-asns.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/bgp/routes/methods/ases/index.md
