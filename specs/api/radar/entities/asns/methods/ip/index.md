---
title: "Get AS details by IP address"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get AS details by IP address

Path: API Reference › Radar › Entities › ASNs

`GET /radar/entities/asns/ip`

URL: `https://api.cloudflare.com/client/v4/radar/entities/asns/ip`

Retrieves the requested autonomous system information based on IP address. Population estimates come from APNIC (refer to https://labs.apnic.net/?p=526).

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `ip` (`radar-get-entities-asn-by-ip.query.ip`; any of, required) — IP address.
  - example: `"8.8.8.8"`
  - any of the following: `string`, `string`
- `format` (`radar-get-entities-asn-by-ip.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar entities asns ip \
    --ip <ip>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/entities/asns/ip \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "ip=$IP"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.radar.entities.asns.ip({ ip: '8.8.8.8' });

console.log(response.asn);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.radar.entities.asns.ip(
    ip="8.8.8.8",
)
print(response.asn)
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
  response, err := client.Radar.Entities.ASNs.IP(context.TODO(), radar.EntityASNIPParams{
    IP: cloudflare.F("8.8.8.8"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ASN)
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
          "asn": 0,
          "category": "ACCESS_ISP",
          "estimatedUsers": 65345,
          "name": "string"
        }
      ],
      "source": "RIPE",
      "website": "https://www.apple.com/support/systemstatus/"
    }
  },
  "success": true
}
```

- `result` (`radar-get-entities-asn-by-ip.response.200.result`; object, required)
  - `asn` (`radar-get-entities-asn-by-ip.response.200.result.asn`; object, required)
    - `asn` (`radar-get-entities-asn-by-ip.response.200.result.asn.asn`; integer, required)
      - example: `714`
    - `category` (`radar-get-entities-asn-by-ip.response.200.result.asn.category`; string, required, nullable) — Inferred network type of the AS: `ACCESS_ISP` (networks connecting end users, plus transit), `HOSTING_CLOUD_CONTENT` (hosting providers, clouds and CDNs) or `ORGANIZATION` (enterprises, universities, governments, banks and IXP route servers). `null` when the AS is not classified.
      - one of `"ACCESS_ISP"`, `"HOSTING_CLOUD_CONTENT"`, `"ORGANIZATION"`, `null` · example: `"ACCESS_ISP"`
    - `country` (`radar-get-entities-asn-by-ip.response.200.result.asn.country`; string, required)
      - example: `"GB"`
    - `countryName` (`radar-get-entities-asn-by-ip.response.200.result.asn.countryName`; string, required)
      - example: `"United Kingdom"`
    - `estimatedUsers` (`radar-get-entities-asn-by-ip.response.200.result.asn.estimatedUsers`; object, required)
      - `locations` (`radar-get-entities-asn-by-ip.response.200.result.asn.estimatedUsers.locations`; array of object, required)
        - `locationAlpha2` (`radar-get-entities-asn-by-ip.response.200.result.asn.estimatedUsers.locations.locationAlpha2`; string, required)
          - example: `"US"`
        - `locationName` (`radar-get-entities-asn-by-ip.response.200.result.asn.estimatedUsers.locations.locationName`; string, required)
          - example: `"United States"`
        - `estimatedUsers` (`radar-get-entities-asn-by-ip.response.200.result.asn.estimatedUsers.locations.estimatedUsers`; integer, optional) — Estimated users per location.
          - example: `16710`
      - `estimatedUsers` (`radar-get-entities-asn-by-ip.response.200.result.asn.estimatedUsers.estimatedUsers`; integer, optional) — Total estimated users.
        - example: `86099`
    - `name` (`radar-get-entities-asn-by-ip.response.200.result.asn.name`; string, required)
      - example: `"Apple Inc."`
    - `orgName` (`radar-get-entities-asn-by-ip.response.200.result.asn.orgName`; string, required)
    - `related` (`radar-get-entities-asn-by-ip.response.200.result.asn.related`; array of object, required)
      - `asn` (`radar-get-entities-asn-by-ip.response.200.result.asn.related.asn`; integer, required)
      - `category` (`radar-get-entities-asn-by-ip.response.200.result.asn.related.category`; string, required, nullable) — Inferred network type of the AS: `ACCESS_ISP` (networks connecting end users, plus transit), `HOSTING_CLOUD_CONTENT` (hosting providers, clouds and CDNs) or `ORGANIZATION` (enterprises, universities, governments, banks and IXP route servers). `null` when the AS is not classified.
        - one of `"ACCESS_ISP"`, `"HOSTING_CLOUD_CONTENT"`, `"ORGANIZATION"`, `null` · example: `"ACCESS_ISP"`
      - `name` (`radar-get-entities-asn-by-ip.response.200.result.asn.related.name`; string, required)
      - `aka` (`radar-get-entities-asn-by-ip.response.200.result.asn.related.aka`; string, optional)
      - `estimatedUsers` (`radar-get-entities-asn-by-ip.response.200.result.asn.related.estimatedUsers`; integer, optional) — Total estimated users.
        - example: `65345`
    - `source` (`radar-get-entities-asn-by-ip.response.200.result.asn.source`; string, required) — Regional Internet Registry.
      - example: `"RIPE"`
    - `website` (`radar-get-entities-asn-by-ip.response.200.result.asn.website`; string, required)
      - example: `"https://www.apple.com/support/systemstatus/"`
    - `aka` (`radar-get-entities-asn-by-ip.response.200.result.asn.aka`; string, optional)
- `success` (`radar-get-entities-asn-by-ip.response.200.success`; boolean, required)
  - example: `true`

### 404

Not found.

#### Example

```json
{
  "error": "Not Found."
}
```

- `error` (`radar-get-entities-asn-by-ip.response.404.error`; string, required)
  - example: `"Not Found."`


Source: https://docs.cf-api-docs.workers.dev/api/radar/entities/asns/methods/ip/index.md
