---
title: "Get ASPA changes over time"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get ASPA changes over time

Path: API Reference › Radar › BGP › RPKI › ASPA

`GET /radar/bgp/rpki/aspa/changes`

URL: `https://api.cloudflare.com/client/v4/radar/bgp/rpki/aspa/changes`

Retrieves ASPA (Autonomous System Provider Authorization) changes over time. Returns daily aggregated changes including additions, removals, and modifications of ASPA objects.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `dateStart` (`radar-get-bgp-rpki-aspa-changes.query.dateStart`; string, optional) — Start of the date range (inclusive). Alternative to `dateRange`; provide together with `dateEnd`.
  - format: `date-time` · example: `"2023-09-01T11:41:33.782Z"`
- `dateEnd` (`radar-get-bgp-rpki-aspa-changes.query.dateEnd`; string, optional) — End of the date range (inclusive). Alternative to `dateRange`; provide together with `dateStart`.
  - format: `date-time` · example: `"2023-09-01T11:41:33.782Z"`
- `asn` (`radar-get-bgp-rpki-aspa-changes.query.asn`; integer, optional) — Filter changes involving this ASN (as customer or provider).
  - example: `13335`
- `includeAsnInfo` (`radar-get-bgp-rpki-aspa-changes.query.includeAsnInfo`; boolean, optional) — Include ASN metadata (name, country) in response.
- `format` (`radar-get-bgp-rpki-aspa-changes.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar bgp rpki aspa changes
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/bgp/rpki/aspa/changes \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.radar.bgp.rpki.aspa.changes();

console.log(response.asnInfo);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.radar.bgp.rpki.aspa.changes()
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
  response, err := client.Radar.BGP.RPKI.ASPA.Changes(context.TODO(), radar.BGPRPKIASPAChangesParams{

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
    "changes": [
      {
        "customersAdded": 0,
        "customersRemoved": 0,
        "date": "2019-08-24T14:15:22Z",
        "entries": [
          {
            "customerAsn": 0,
            "providers": [
              0
            ],
            "type": "CustomerAdded"
          }
        ],
        "providersAdded": 0,
        "providersRemoved": 0,
        "totalCount": 0
      }
    ],
    "meta": {
      "dataTime": "2019-08-24T14:15:22Z",
      "queryTime": "2019-08-24T14:15:22Z"
    }
  },
  "success": true
}
```

- `result` (`radar-get-bgp-rpki-aspa-changes.response.200.result`; object, required)
  - `asnInfo` (`radar-get-bgp-rpki-aspa-changes.response.200.result.asnInfo`; object, required)
    - `13335` (`radar-get-bgp-rpki-aspa-changes.response.200.result.asnInfo.13335`; object, required)
      - `asn` (`radar-get-bgp-rpki-aspa-changes.response.200.result.asnInfo.13335.asn`; integer, required) — ASN number.
      - `country` (`radar-get-bgp-rpki-aspa-changes.response.200.result.asnInfo.13335.country`; string, required) — Alpha-2 country code.
      - `name` (`radar-get-bgp-rpki-aspa-changes.response.200.result.asnInfo.13335.name`; string, required) — AS name.
  - `changes` (`radar-get-bgp-rpki-aspa-changes.response.200.result.changes`; array of object, required)
    - `customersAdded` (`radar-get-bgp-rpki-aspa-changes.response.200.result.changes.customersAdded`; integer, required) — Number of new ASPA objects created.
    - `customersRemoved` (`radar-get-bgp-rpki-aspa-changes.response.200.result.changes.customersRemoved`; integer, required) — Number of ASPA objects deleted.
    - `date` (`radar-get-bgp-rpki-aspa-changes.response.200.result.changes.date`; string, required) — Date of the changes in ISO 8601 format.
      - format: `date-time`
    - `entries` (`radar-get-bgp-rpki-aspa-changes.response.200.result.changes.entries`; array of object, required)
      - `customerAsn` (`radar-get-bgp-rpki-aspa-changes.response.200.result.changes.entries.customerAsn`; integer, required) — The customer ASN affected.
      - `providers` (`radar-get-bgp-rpki-aspa-changes.response.200.result.changes.entries.providers`; array of integer, required)
      - `type` (`radar-get-bgp-rpki-aspa-changes.response.200.result.changes.entries.type`; string, required)
        - one of `"CustomerAdded"`, `"CustomerRemoved"`, `"ProvidersAdded"`, `"ProvidersRemoved"`
    - `providersAdded` (`radar-get-bgp-rpki-aspa-changes.response.200.result.changes.providersAdded`; integer, required) — Number of providers added to existing objects.
    - `providersRemoved` (`radar-get-bgp-rpki-aspa-changes.response.200.result.changes.providersRemoved`; integer, required) — Number of providers removed from existing objects.
    - `totalCount` (`radar-get-bgp-rpki-aspa-changes.response.200.result.changes.totalCount`; integer, required) — Running total of active ASPA objects after this day.
  - `meta` (`radar-get-bgp-rpki-aspa-changes.response.200.result.meta`; object, required)
    - `dataTime` (`radar-get-bgp-rpki-aspa-changes.response.200.result.meta.dataTime`; string, required) — Timestamp of the underlying data.
      - format: `date-time`
    - `queryTime` (`radar-get-bgp-rpki-aspa-changes.response.200.result.meta.queryTime`; string, required) — Timestamp when the query was executed.
      - format: `date-time`
- `success` (`radar-get-bgp-rpki-aspa-changes.response.200.success`; boolean, required)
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

- `errors` (`radar-get-bgp-rpki-aspa-changes.response.400.errors`; array of object, required)
  - `message` (`radar-get-bgp-rpki-aspa-changes.response.400.errors.message`; string, required)
- `result` (`radar-get-bgp-rpki-aspa-changes.response.400.result`; object, required)
- `success` (`radar-get-bgp-rpki-aspa-changes.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/bgp/rpki/aspa/methods/changes/index.md
