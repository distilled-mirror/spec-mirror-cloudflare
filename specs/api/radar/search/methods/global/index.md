---
title: "Search for locations, ASes, reports, and more"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Search for locations, ASes, reports, and more

Path: API Reference › Radar › Search

`GET /radar/search/global`

URL: `https://api.cloudflare.com/client/v4/radar/search/global`

Searches for locations, autonomous systems, reports, bots, bot operators, certificate logs, certificate authorities, industries, verticals, CVEs and Zero Wire briefings. Location names can be localized by sending an `Accept-Language` HTTP header with a BCP 47 language tag (e.g., `Accept-Language: pt-PT`). The full quality-value chain is supported (e.g., `pt-PT,pt;q=0.9,en;q=0.8`). ASN, ADM1 and ADM2 results include an `entity` with details about the matched entity.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `query` (`radar-get-search-global.query.query`; string, required) — String used to perform the search operation.
  - example: `"United"`
- `limit` (`radar-get-search-global.query.limit`; integer, optional) — Limits the number of objects returned in the response.
  - minimum: `0` · default: `5` · example: `5`
- `limitPerGroup` (`radar-get-search-global.query.limitPerGroup`; number, optional) — Limits the number of objects per search category.
- `include` (`radar-get-search-global.query.include`; array of string, optional) — Search types included in results.
- `exclude` (`radar-get-search-global.query.exclude`; array of string, optional) — Search types excluded from results.
- `format` (`radar-get-search-global.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar search global \
    --query <query>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/search/global \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "query=$QUERY"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.radar.search.global({ query: 'United' });

console.log(response.search);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.radar.search.global_(
    query="United",
)
print(response.search)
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
  response, err := client.Radar.Search.Global(context.TODO(), radar.SearchGlobalParams{
    Query: cloudflare.F("United"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Search)
}

```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "search": [
      {
        "code": "13335",
        "entity": {
          "aka": "string",
          "asn": 714,
          "category": "ACCESS_ISP",
          "country": "GB",
          "name": "Apple Inc."
        },
        "name": "Cloudflare",
        "type": "asn"
      }
    ]
  },
  "success": true
}
```

- `result` (`radar-get-search-global.response.200.result`; object, required)
  - `search` (`radar-get-search-global.response.200.result.search`; array of object, required)
    - `code` (`radar-get-search-global.response.200.result.search.code`; string, required)
      - example: `"13335"`
    - `name` (`radar-get-search-global.response.200.result.search.name`; string, required)
      - example: `"Cloudflare"`
    - `type` (`radar-get-search-global.response.200.result.search.type`; string, required)
      - example: `"asn"`
    - `entity` (`radar-get-search-global.response.200.result.search.entity`; any of, optional) — Matched entity: an AS for `asn` results, a geolocation for `adm1` and `adm2`. Null for other types.
      - any of the following:
        - `object`
          - `aka` (`radar-get-search-global.response.200.result.search.entity.1.aka`; string, required, nullable) — Alternative name of the AS.
          - `asn` (`radar-get-search-global.response.200.result.search.entity.1.asn`; integer, required) — AS number.
            - example: `714`
          - `category` (`radar-get-search-global.response.200.result.search.entity.1.category`; string, required, nullable) — Inferred network type of the AS: `ACCESS_ISP` (networks connecting end users, plus transit), `HOSTING_CLOUD_CONTENT` (hosting providers, clouds and CDNs) or `ORGANIZATION` (enterprises, universities, governments, banks and IXP route servers). `null` when the AS is not classified.
            - one of `"ACCESS_ISP"`, `"HOSTING_CLOUD_CONTENT"`, `"ORGANIZATION"`, `null` · example: `"ACCESS_ISP"`
          - `country` (`radar-get-search-global.response.200.result.search.entity.1.country`; string, required, nullable) — Alpha-2 code of the country or territory where the AS is registered.
            - example: `"GB"`
          - `name` (`radar-get-search-global.response.200.result.search.entity.1.name`; string, required, nullable) — AS name.
            - example: `"Apple Inc."`
        - `object`
          - `geoId` (`radar-get-search-global.response.200.result.search.entity.2.geoId`; string, required) — GeoNames ID of the geolocation.
            - example: `"2267056"`
          - `name` (`radar-get-search-global.response.200.result.search.entity.2.name`; string, required) — Localized name of the geolocation.
            - example: `"Lisbon"`
          - `parent` (`radar-get-search-global.response.200.result.search.entity.2.parent`; object, required, nullable) — Parent geolocation (country for `adm1`, `adm1` for `adm2`).
            - `code` (`radar-get-search-global.response.200.result.search.entity.2.parent.code`; string, required, nullable) — Code of the parent: alpha-2 code for a country, subdivision code for an `adm1`.
              - example: `"PT"`
            - `name` (`radar-get-search-global.response.200.result.search.entity.2.parent.name`; string, required) — Localized name of the parent geolocation.
              - example: `"Portugal"`
            - `type` (`radar-get-search-global.response.200.result.search.entity.2.parent.type`; string, required) — Type of the parent geolocation, such as `COUNTRY` or `ADM1`.
              - example: `"COUNTRY"`
- `success` (`radar-get-search-global.response.200.success`; boolean, required)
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

- `errors` (`radar-get-search-global.response.400.errors`; array of object, required)
  - `message` (`radar-get-search-global.response.400.errors.message`; string, required)
- `result` (`radar-get-search-global.response.400.result`; object, required)
- `success` (`radar-get-search-global.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/search/methods/global/index.md
