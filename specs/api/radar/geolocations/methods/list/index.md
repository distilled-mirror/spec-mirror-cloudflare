---
title: "List Geolocations"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Geolocations

Path: API Reference › Radar › Geolocations

`GET /radar/geolocations`

URL: `https://api.cloudflare.com/client/v4/radar/geolocations`

Retrieves a list of geolocations. Geolocation names can be localized by sending an `Accept-Language` HTTP header with a BCP 47 language tag (e.g., `Accept-Language: pt-PT`). The full quality-value chain is supported (e.g., `pt-PT,pt;q=0.9,en;q=0.8`).

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `limit` (`radar-get-geolocations.query.limit`; integer, optional) — Limits the number of objects returned in the response.
  - minimum: `0` · default: `5` · example: `5`
- `offset` (`radar-get-geolocations.query.offset`; integer, optional) — Skips the specified number of objects before fetching the results.
  - minimum: `0` · example: `0`
- `geoId` (`radar-get-geolocations.query.geoId`; string, optional) — Filters results by geolocation. Specify a comma-separated list of GeoNames IDs.
  - example: `"3190509,360689"`
- `location` (`radar-get-geolocations.query.location`; string, optional) — Filters results by location. Specify a comma-separated list of alpha-2 location codes.
  - example: `"US,CA"`
- `format` (`radar-get-geolocations.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar geolocations list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/geolocations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const geolocations = await client.radar.geolocations.list();

console.log(geolocations.geolocations);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
geolocations = client.radar.geolocations.list()
print(geolocations.geolocations)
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
  geolocations, err := client.Radar.Geolocations.List(context.TODO(), radar.GeolocationListParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", geolocations.Geolocations)
}

```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "geolocations": [
      {
        "code": "PT-11",
        "geoId": "2267056",
        "latitude": "10",
        "locale": "pt-PT",
        "longitude": "10",
        "name": "Lisbon",
        "parent": {
          "code": "PT-11",
          "geoId": "2267056",
          "latitude": "10",
          "locale": "pt-PT",
          "longitude": "10",
          "name": "Lisbon",
          "parent": {
            "code": "PT-11",
            "geoId": "2267056",
            "latitude": "10",
            "locale": "pt-PT",
            "longitude": "10",
            "name": "Lisbon",
            "type": "CONTINENT"
          },
          "type": "CONTINENT"
        },
        "type": "CONTINENT"
      }
    ]
  },
  "success": true
}
```

- `result` (`radar-get-geolocations.response.200.result`; object, required)
  - `geolocations` (`radar-get-geolocations.response.200.result.geolocations`; array of object, required)
    - `geoId` (`radar-get-geolocations.response.200.result.geolocations.geoId`; string, required)
      - example: `"2267056"`
    - `latitude` (`radar-get-geolocations.response.200.result.geolocations.latitude`; string, required) — A numeric string.
      - pattern: `^-?\d+(\.\d+)?$` · example: `"10"`
    - `longitude` (`radar-get-geolocations.response.200.result.geolocations.longitude`; string, required) — A numeric string.
      - pattern: `^-?\d+(\.\d+)?$` · example: `"10"`
    - `name` (`radar-get-geolocations.response.200.result.geolocations.name`; string, required)
      - example: `"Lisbon"`
    - `parent` (`radar-get-geolocations.response.200.result.geolocations.parent`; object, required)
      - `geoId` (`radar-get-geolocations.response.200.result.geolocations.parent.geoId`; string, required)
        - example: `"2267056"`
      - `latitude` (`radar-get-geolocations.response.200.result.geolocations.parent.latitude`; string, required) — A numeric string.
        - pattern: `^-?\d+(\.\d+)?$` · example: `"10"`
      - `longitude` (`radar-get-geolocations.response.200.result.geolocations.parent.longitude`; string, required) — A numeric string.
        - pattern: `^-?\d+(\.\d+)?$` · example: `"10"`
      - `name` (`radar-get-geolocations.response.200.result.geolocations.parent.name`; string, required)
        - example: `"Lisbon"`
      - `parent` (`radar-get-geolocations.response.200.result.geolocations.parent.parent`; object, required)
        - `geoId` (`radar-get-geolocations.response.200.result.geolocations.parent.parent.geoId`; string, required)
          - example: `"2267056"`
        - `latitude` (`radar-get-geolocations.response.200.result.geolocations.parent.parent.latitude`; string, required) — A numeric string.
          - pattern: `^-?\d+(\.\d+)?$` · example: `"10"`
        - `longitude` (`radar-get-geolocations.response.200.result.geolocations.parent.parent.longitude`; string, required) — A numeric string.
          - pattern: `^-?\d+(\.\d+)?$` · example: `"10"`
        - `name` (`radar-get-geolocations.response.200.result.geolocations.parent.parent.name`; string, required)
          - example: `"Lisbon"`
        - `type` (`radar-get-geolocations.response.200.result.geolocations.parent.parent.type`; string, required) — The type of the geolocation.
          - one of `"CONTINENT"`, `"COUNTRY"`, `"ADM1"`
        - `code` (`radar-get-geolocations.response.200.result.geolocations.parent.parent.code`; string, optional)
          - example: `"PT-11"`
        - `locale` (`radar-get-geolocations.response.200.result.geolocations.parent.parent.locale`; string, optional) — BCP 47 locale code used for the geolocation name translation
          - example: `"pt-PT"`
      - `type` (`radar-get-geolocations.response.200.result.geolocations.parent.type`; string, required) — The type of the geolocation.
        - one of `"CONTINENT"`, `"COUNTRY"`, `"ADM1"`
      - `code` (`radar-get-geolocations.response.200.result.geolocations.parent.code`; string, optional)
        - example: `"PT-11"`
      - `locale` (`radar-get-geolocations.response.200.result.geolocations.parent.locale`; string, optional) — BCP 47 locale code used for the geolocation name translation
        - example: `"pt-PT"`
    - `type` (`radar-get-geolocations.response.200.result.geolocations.type`; string, required) — The type of the geolocation.
      - one of `"CONTINENT"`, `"COUNTRY"`, `"ADM1"`
    - `code` (`radar-get-geolocations.response.200.result.geolocations.code`; string, optional)
      - example: `"PT-11"`
    - `locale` (`radar-get-geolocations.response.200.result.geolocations.locale`; string, optional) — BCP 47 locale code used for the geolocation name translation
      - example: `"pt-PT"`
- `success` (`radar-get-geolocations.response.200.success`; boolean, required)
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

- `errors` (`radar-get-geolocations.response.400.errors`; array of object, required)
  - `message` (`radar-get-geolocations.response.400.errors.message`; string, required)
- `result` (`radar-get-geolocations.response.400.result`; object, required)
- `success` (`radar-get-geolocations.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/geolocations/methods/list/index.md
