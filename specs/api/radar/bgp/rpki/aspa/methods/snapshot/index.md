---
title: "Get ASPA objects snapshot"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get ASPA objects snapshot

Path: API Reference › Radar › BGP › RPKI › ASPA

`GET /radar/bgp/rpki/aspa/snapshot`

URL: `https://api.cloudflare.com/client/v4/radar/bgp/rpki/aspa/snapshot`

Retrieves current or historical ASPA (Autonomous System Provider Authorization) objects. ASPA objects define which ASNs are authorized upstream providers for a customer ASN.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `customerAsn` (`radar-get-bgp-rpki-aspa-snapshot.query.customerAsn`; integer, optional) — Filter by customer ASN (the ASN publishing the ASPA object).
  - example: `13335`
- `providerAsn` (`radar-get-bgp-rpki-aspa-snapshot.query.providerAsn`; integer, optional) — Filter by provider ASN (an authorized upstream provider in ASPA objects).
  - example: `174`
- `date` (`radar-get-bgp-rpki-aspa-snapshot.query.date`; string, optional) — Filters results by the specified datetime (ISO 8601).
  - format: `date-time` · example: `"2024-09-19T00:00:00Z"`
- `includeAsnInfo` (`radar-get-bgp-rpki-aspa-snapshot.query.includeAsnInfo`; boolean, optional) — Include ASN metadata (name, country) in response.
- `format` (`radar-get-bgp-rpki-aspa-snapshot.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar bgp rpki aspa snapshot
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/bgp/rpki/aspa/snapshot \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.radar.bgp.rpki.aspa.snapshot();

console.log(response.asnInfo);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.radar.bgp.rpki.aspa.snapshot()
print(response.asn_info)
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
  response, err := client.Radar.BGP.RPKI.ASPA.Snapshot(context.TODO(), radar.BGPRPKIASPASnapshotParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ASNInfo)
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
        "asn": 0,
        "country": "string",
        "name": "string"
      }
    },
    "aspaObjects": [
      {
        "customerAsn": 0,
        "providers": [
          0
        ]
      }
    ],
    "meta": {
      "dataTime": "2019-08-24T14:15:22Z",
      "queryTime": "2019-08-24T14:15:22Z",
      "totalCount": 0
    }
  },
  "success": true
}
```

- `result` (`radar-get-bgp-rpki-aspa-snapshot.response.200.result`; object, required)
  - `asnInfo` (`radar-get-bgp-rpki-aspa-snapshot.response.200.result.asnInfo`; object, required)
    - `13335` (`radar-get-bgp-rpki-aspa-snapshot.response.200.result.asnInfo.13335`; object, required)
      - `asn` (`radar-get-bgp-rpki-aspa-snapshot.response.200.result.asnInfo.13335.asn`; integer, required) — ASN number.
      - `country` (`radar-get-bgp-rpki-aspa-snapshot.response.200.result.asnInfo.13335.country`; string, required) — Alpha-2 country code.
      - `name` (`radar-get-bgp-rpki-aspa-snapshot.response.200.result.asnInfo.13335.name`; string, required) — AS name.
  - `aspaObjects` (`radar-get-bgp-rpki-aspa-snapshot.response.200.result.aspaObjects`; array of object, required)
    - `customerAsn` (`radar-get-bgp-rpki-aspa-snapshot.response.200.result.aspaObjects.customerAsn`; integer, required) — The customer ASN publishing the ASPA object.
    - `providers` (`radar-get-bgp-rpki-aspa-snapshot.response.200.result.aspaObjects.providers`; array of integer, required)
  - `meta` (`radar-get-bgp-rpki-aspa-snapshot.response.200.result.meta`; object, required)
    - `dataTime` (`radar-get-bgp-rpki-aspa-snapshot.response.200.result.meta.dataTime`; string, required) — Timestamp of the underlying data.
      - format: `date-time`
    - `queryTime` (`radar-get-bgp-rpki-aspa-snapshot.response.200.result.meta.queryTime`; string, required) — Timestamp when the query was executed.
      - format: `date-time`
    - `totalCount` (`radar-get-bgp-rpki-aspa-snapshot.response.200.result.meta.totalCount`; integer, required) — Total number of ASPA objects.
- `success` (`radar-get-bgp-rpki-aspa-snapshot.response.200.success`; boolean, required)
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

- `errors` (`radar-get-bgp-rpki-aspa-snapshot.response.400.errors`; array of object, required)
  - `message` (`radar-get-bgp-rpki-aspa-snapshot.response.400.errors.message`; string, required)
- `result` (`radar-get-bgp-rpki-aspa-snapshot.response.400.result`; object, required)
- `success` (`radar-get-bgp-rpki-aspa-snapshot.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/bgp/rpki/aspa/methods/snapshot/index.md
