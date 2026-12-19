---
title: "Get IRR AS-SETs that an AS is a member of"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get IRR AS-SETs that an AS is a member of

Path: API Reference › Radar › Entities › ASNs

`GET /radar/entities/asns/{asn}/as_set`

URL: `https://api.cloudflare.com/client/v4/radar/entities/asns/{asn}/as_set`

Retrieves Internet Routing Registry AS-SETs that an AS is a member of.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `asn` (`radar-get-asns-as-set.path.asn`; integer, required) — Retrieves all AS-SETs that the given AS is a member of.
  - example: `3`

## Query parameters

- `format` (`radar-get-asns-as-set.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar entities asns as-set <asn>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/entities/asns/$ASN/as_set \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.radar.entities.asns.asSet(3);

console.log(response.as_sets);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.radar.entities.asns.as_set(
    asn=3,
)
print(response.as_sets)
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
  response, err := client.Radar.Entities.ASNs.AsSet(
    context.TODO(),
    int64(3),
    radar.EntityASNAsSetParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.AsSets)
}

```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "as_sets": [
      {
        "as_members_count": 0,
        "as_set_members_count": 0,
        "as_set_upstreams_count": 0,
        "asn_cone_size": 0,
        "hierarchical_asn": 0,
        "inferred_asn": 0,
        "irr_sources": [
          "string"
        ],
        "name": "string",
        "peeringdb_asn": 0
      }
    ],
    "paths": [
      [
        "string"
      ]
    ]
  },
  "success": true
}
```

- `result` (`radar-get-asns-as-set.response.200.result`; object, required)
  - `as_sets` (`radar-get-asns-as-set.response.200.result.as_sets`; array of object, required)
    - `as_members_count` (`radar-get-asns-as-set.response.200.result.as_sets.as_members_count`; integer, required) — The number of AS members in the AS-SET
    - `as_set_members_count` (`radar-get-asns-as-set.response.200.result.as_sets.as_set_members_count`; integer, required) — The number of AS-SET members in the AS-SET
    - `as_set_upstreams_count` (`radar-get-asns-as-set.response.200.result.as_sets.as_set_upstreams_count`; integer, required) — The number of recursive upstream AS-SETs
    - `asn_cone_size` (`radar-get-asns-as-set.response.200.result.as_sets.asn_cone_size`; integer, required) — The number of unique ASNs in the AS-SETs recursive downstream
    - `irr_sources` (`radar-get-asns-as-set.response.200.result.as_sets.irr_sources`; array of string, required) — The IRR sources of the AS-SET
    - `name` (`radar-get-asns-as-set.response.200.result.as_sets.name`; string, required) — The name of the AS-SET
    - `hierarchical_asn` (`radar-get-asns-as-set.response.200.result.as_sets.hierarchical_asn`; integer, optional) — The AS number following hierarchical AS-SET name
    - `inferred_asn` (`radar-get-asns-as-set.response.200.result.as_sets.inferred_asn`; integer, optional) — The inferred AS number of the AS-SET
    - `peeringdb_asn` (`radar-get-asns-as-set.response.200.result.as_sets.peeringdb_asn`; integer, optional) — The AS number matching PeeringDB record
  - `paths` (`radar-get-asns-as-set.response.200.result.paths`; array of array\<string\>, required) — Paths from the AS-SET that include the given AS to its upstreams recursively
- `success` (`radar-get-asns-as-set.response.200.success`; boolean, required)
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

- `errors` (`radar-get-asns-as-set.response.400.errors`; array of object, required)
  - `message` (`radar-get-asns-as-set.response.400.errors.message`; string, required)
- `result` (`radar-get-asns-as-set.response.400.result`; object, required)
- `success` (`radar-get-asns-as-set.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/entities/asns/methods/as-set/index.md
