---
title: "List autonomous systems"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List autonomous systems

Path: API Reference › Radar › Entities › ASNs

`GET /radar/entities/asns`

URL: `https://api.cloudflare.com/client/v4/radar/entities/asns`

Retrieves a list of autonomous systems.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `limit` (`radar-get-entities-asn-list.query.limit`; integer, optional) — Limits the number of objects returned in the response.
  - minimum: `0` · default: `5` · example: `5`
- `offset` (`radar-get-entities-asn-list.query.offset`; integer, optional) — Skips the specified number of objects before fetching the results.
  - minimum: `0` · example: `0`
- `asn` (`radar-get-entities-asn-list.query.asn`; string, optional) — Filters results by Autonomous System. Specify one or more Autonomous System Numbers (ASNs) as a comma-separated list.
  - example: `"174,7922"`
- `location` (`radar-get-entities-asn-list.query.location`; string, optional) — Filters results by location. Specify an alpha-2 location code.
  - maxLength: `2` · minLength: `2` · example: `"US"`
- `orderBy` (`radar-get-entities-asn-list.query.orderBy`; string, optional) — Specifies the metric to order the ASNs by.
  - one of `"ASN"`, `"POPULATION"` · default: `"ASN"`
- `format` (`radar-get-entities-asn-list.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar entities asns list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/entities/asns \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const asns = await client.radar.entities.asns.list();

console.log(asns.asns);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
asns = client.radar.entities.asns.list()
print(asns.asns)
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
  asns, err := client.Radar.Entities.ASNs.List(context.TODO(), radar.EntityASNListParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", asns.ASNs)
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
        "aka": "string",
        "asn": 714,
        "category": "ACCESS_ISP",
        "country": "GB",
        "countryName": "United Kingdom",
        "estimatedUsers": {
          "estimatedUsers": 86099
        },
        "name": "Apple Inc.",
        "orgName": "string",
        "website": "https://www.apple.com/support/systemstatus/"
      }
    ]
  },
  "success": true
}
```

- `result` (`radar-get-entities-asn-list.response.200.result`; object, required)
  - `asns` (`radar-get-entities-asn-list.response.200.result.asns`; array of object, required)
    - `asn` (`radar-get-entities-asn-list.response.200.result.asns.asn`; integer, required)
      - example: `714`
    - `category` (`radar-get-entities-asn-list.response.200.result.asns.category`; string, required, nullable) — Inferred network type of the AS: `ACCESS_ISP` (networks connecting end users, plus transit), `HOSTING_CLOUD_CONTENT` (hosting providers, clouds and CDNs) or `ORGANIZATION` (enterprises, universities, governments, banks and IXP route servers). `null` when the AS is not classified.
      - one of `"ACCESS_ISP"`, `"HOSTING_CLOUD_CONTENT"`, `"ORGANIZATION"`, `null` · example: `"ACCESS_ISP"`
    - `country` (`radar-get-entities-asn-list.response.200.result.asns.country`; string, required)
      - example: `"GB"`
    - `countryName` (`radar-get-entities-asn-list.response.200.result.asns.countryName`; string, required)
      - example: `"United Kingdom"`
    - `estimatedUsers` (`radar-get-entities-asn-list.response.200.result.asns.estimatedUsers`; object, required)
      - `estimatedUsers` (`radar-get-entities-asn-list.response.200.result.asns.estimatedUsers.estimatedUsers`; integer, optional) — Total estimated users.
        - example: `86099`
    - `name` (`radar-get-entities-asn-list.response.200.result.asns.name`; string, required)
      - example: `"Apple Inc."`
    - `aka` (`radar-get-entities-asn-list.response.200.result.asns.aka`; string, optional)
    - `orgName` (`radar-get-entities-asn-list.response.200.result.asns.orgName`; string, optional)
    - `website` (`radar-get-entities-asn-list.response.200.result.asns.website`; string, optional)
      - example: `"https://www.apple.com/support/systemstatus/"`
- `success` (`radar-get-entities-asn-list.response.200.success`; boolean, required)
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

- `errors` (`radar-get-entities-asn-list.response.400.errors`; array of object, required)
  - `message` (`radar-get-entities-asn-list.response.400.errors.message`; string, required)
- `result` (`radar-get-entities-asn-list.response.400.result`; object, required)
- `success` (`radar-get-entities-asn-list.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/entities/asns/methods/list/index.md
