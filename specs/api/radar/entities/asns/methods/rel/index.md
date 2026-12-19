---
title: "Get AS-level relationships by ASN"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get AS-level relationships by ASN

Path: API Reference › Radar › Entities › ASNs

`GET /radar/entities/asns/{asn}/rel`

URL: `https://api.cloudflare.com/client/v4/radar/entities/asns/{asn}/rel`

Retrieves AS-level relationship for given networks.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `asn` (`radar-get-asns-rel.path.asn`; integer, required) — Retrieves all ASNs with provider-customer or peering relationships with the given ASN.
  - example: `3`

## Query parameters

- `asn2` (`radar-get-asns-rel.query.asn2`; integer, optional) — Retrieves the AS relationship of ASN2 with respect to the given ASN.
- `format` (`radar-get-asns-rel.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar entities asns rel <asn>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/entities/asns/$ASN/rel \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.radar.entities.asns.rel(3);

console.log(response.meta);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.radar.entities.asns.rel(
    asn=3,
)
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
  response, err := client.Radar.Entities.ASNs.Rel(
    context.TODO(),
    int64(3),
    radar.EntityASNRelParams{

    },
  )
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
    "rels": [
      {
        "asn1": 0,
        "asn1_country": "string",
        "asn1_name": "string",
        "asn2": 0,
        "asn2_country": "string",
        "asn2_name": "string",
        "rel": "string"
      }
    ]
  },
  "success": true
}
```

- `result` (`radar-get-asns-rel.response.200.result`; object, required)
  - `meta` (`radar-get-asns-rel.response.200.result.meta`; object, required)
    - `data_time` (`radar-get-asns-rel.response.200.result.meta.data_time`; string, required)
    - `query_time` (`radar-get-asns-rel.response.200.result.meta.query_time`; string, required)
    - `total_peers` (`radar-get-asns-rel.response.200.result.meta.total_peers`; integer, required)
  - `rels` (`radar-get-asns-rel.response.200.result.rels`; array of object, required)
    - `asn1` (`radar-get-asns-rel.response.200.result.rels.asn1`; integer, required)
    - `asn1_country` (`radar-get-asns-rel.response.200.result.rels.asn1_country`; string, required)
    - `asn1_name` (`radar-get-asns-rel.response.200.result.rels.asn1_name`; string, required)
    - `asn2` (`radar-get-asns-rel.response.200.result.rels.asn2`; integer, required)
    - `asn2_country` (`radar-get-asns-rel.response.200.result.rels.asn2_country`; string, required)
    - `asn2_name` (`radar-get-asns-rel.response.200.result.rels.asn2_name`; string, required)
    - `rel` (`radar-get-asns-rel.response.200.result.rels.rel`; string, required)
- `success` (`radar-get-asns-rel.response.200.success`; boolean, required)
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

- `errors` (`radar-get-asns-rel.response.400.errors`; array of object, required)
  - `message` (`radar-get-asns-rel.response.400.errors.message`; string, required)
- `result` (`radar-get-asns-rel.response.400.result`; object, required)
- `success` (`radar-get-asns-rel.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/entities/asns/methods/rel/index.md
