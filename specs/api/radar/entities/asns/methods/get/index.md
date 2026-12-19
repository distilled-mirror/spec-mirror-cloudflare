---
title: "Get AS details by ASN"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get AS details by ASN

Path: API Reference › Radar › Entities › ASNs

`GET /radar/entities/asns/{asn}`

URL: `https://api.cloudflare.com/client/v4/radar/entities/asns/{asn}`

Retrieves the requested autonomous system information. (A confidence level below `5` indicates a low level of confidence in the traffic data - normally this happens because Cloudflare has a small amount of traffic from/to this AS). Population estimates come from APNIC (refer to https://labs.apnic.net/?p=526).

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `asn` (`radar-get-entities-asn-by-id.path.asn`; integer, required) — Single Autonomous System Number (ASN) as integer.
  - example: `174`

## Query parameters

- `includeConfidenceLevel` (`radar-get-entities-asn-by-id.query.includeConfidenceLevel`; boolean, optional) — Include the traffic data confidence level in the response. Set to `false` to skip it and get a faster response.
  - default: `true`
- `format` (`radar-get-entities-asn-by-id.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar entities asns get <asn>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/entities/asns/$ASN \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const asn = await client.radar.entities.asns.get(174);

console.log(asn.asn);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
asn = client.radar.entities.asns.get(
    asn=174,
)
print(asn.asn)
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
  asn, err := client.Radar.Entities.ASNs.Get(
    context.TODO(),
    int64(174),
    radar.EntityASNGetParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", asn.ASN)
}

```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "asn": {
      "aka": "string",
      "asn": 714,
      "category": "ACCESS_ISP",
      "confidenceLevel": 5,
      "country": "GB",
      "countryName": "United Kingdom",
      "estimatedUsers": {
        "estimatedUsers": 86099,
        "locations": [
          {
            "estimatedUsers": 16710,
            "locationAlpha2": "US",
            "locationName": "United States"
          }
        ]
      },
      "name": "Apple Inc.",
      "orgName": "string",
      "related": [
        {
          "aka": "string",
          "asn": 174,
          "category": "ACCESS_ISP",
          "estimatedUsers": 65345,
          "name": "Cogent-174"
        }
      ],
      "source": "RIPE",
      "website": "https://www.apple.com/support/systemstatus/"
    }
  },
  "success": true
}
```

- `result` (`radar-get-entities-asn-by-id.response.200.result`; object, required)
  - `asn` (`radar-get-entities-asn-by-id.response.200.result.asn`; object, required)
    - `asn` (`radar-get-entities-asn-by-id.response.200.result.asn.asn`; integer, required)
      - example: `714`
    - `category` (`radar-get-entities-asn-by-id.response.200.result.asn.category`; string, required, nullable) — Inferred network type of the AS: `ACCESS_ISP` (networks connecting end users, plus transit), `HOSTING_CLOUD_CONTENT` (hosting providers, clouds and CDNs) or `ORGANIZATION` (enterprises, universities, governments, banks and IXP route servers). `null` when the AS is not classified.
      - one of `"ACCESS_ISP"`, `"HOSTING_CLOUD_CONTENT"`, `"ORGANIZATION"`, `null` · example: `"ACCESS_ISP"`
    - `country` (`radar-get-entities-asn-by-id.response.200.result.asn.country`; string, required)
      - example: `"GB"`
    - `countryName` (`radar-get-entities-asn-by-id.response.200.result.asn.countryName`; string, required)
      - example: `"United Kingdom"`
    - `estimatedUsers` (`radar-get-entities-asn-by-id.response.200.result.asn.estimatedUsers`; object, required)
      - `locations` (`radar-get-entities-asn-by-id.response.200.result.asn.estimatedUsers.locations`; array of object, required)
        - `locationAlpha2` (`radar-get-entities-asn-by-id.response.200.result.asn.estimatedUsers.locations.locationAlpha2`; string, required)
          - example: `"US"`
        - `locationName` (`radar-get-entities-asn-by-id.response.200.result.asn.estimatedUsers.locations.locationName`; string, required)
          - example: `"United States"`
        - `estimatedUsers` (`radar-get-entities-asn-by-id.response.200.result.asn.estimatedUsers.locations.estimatedUsers`; integer, optional) — Estimated users per location.
          - example: `16710`
      - `estimatedUsers` (`radar-get-entities-asn-by-id.response.200.result.asn.estimatedUsers.estimatedUsers`; integer, optional) — Total estimated users.
        - example: `86099`
    - `name` (`radar-get-entities-asn-by-id.response.200.result.asn.name`; string, required)
      - example: `"Apple Inc."`
    - `orgName` (`radar-get-entities-asn-by-id.response.200.result.asn.orgName`; string, required)
    - `related` (`radar-get-entities-asn-by-id.response.200.result.asn.related`; array of object, required)
      - `asn` (`radar-get-entities-asn-by-id.response.200.result.asn.related.asn`; integer, required)
        - example: `174`
      - `category` (`radar-get-entities-asn-by-id.response.200.result.asn.related.category`; string, required, nullable) — Inferred network type of the AS: `ACCESS_ISP` (networks connecting end users, plus transit), `HOSTING_CLOUD_CONTENT` (hosting providers, clouds and CDNs) or `ORGANIZATION` (enterprises, universities, governments, banks and IXP route servers). `null` when the AS is not classified.
        - one of `"ACCESS_ISP"`, `"HOSTING_CLOUD_CONTENT"`, `"ORGANIZATION"`, `null` · example: `"ACCESS_ISP"`
      - `name` (`radar-get-entities-asn-by-id.response.200.result.asn.related.name`; string, required)
        - example: `"Cogent-174"`
      - `aka` (`radar-get-entities-asn-by-id.response.200.result.asn.related.aka`; string, optional)
      - `estimatedUsers` (`radar-get-entities-asn-by-id.response.200.result.asn.related.estimatedUsers`; integer, optional) — Total estimated users.
        - example: `65345`
    - `source` (`radar-get-entities-asn-by-id.response.200.result.asn.source`; string, required) — Regional Internet Registry.
      - example: `"RIPE"`
    - `website` (`radar-get-entities-asn-by-id.response.200.result.asn.website`; string, required)
      - example: `"https://www.apple.com/support/systemstatus/"`
    - `aka` (`radar-get-entities-asn-by-id.response.200.result.asn.aka`; string, optional)
    - `confidenceLevel` (`radar-get-entities-asn-by-id.response.200.result.asn.confidenceLevel`; integer, optional) — Omitted when `includeConfidenceLevel` is `false`.
      - example: `5`
- `success` (`radar-get-entities-asn-by-id.response.200.success`; boolean, required)
  - example: `true`

### 404

Not found.

#### Example

```json
{
  "error": "Not Found."
}
```

- `error` (`radar-get-entities-asn-by-id.response.404.error`; string, required)
  - example: `"Not Found."`


Source: https://docs.cf-api-docs.workers.dev/api/radar/entities/asns/methods/get/index.md
