---
title: "Get Geolocation details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Geolocation details

Path: API Reference › Radar › Geolocations

`GET /radar/geolocations/{geo_id}`

URL: `https://api.cloudflare.com/client/v4/radar/geolocations/{geo_id}`

Retrieves the requested Geolocation information. Geolocation names can be localized by sending an `Accept-Language` HTTP header with a BCP 47 language tag (e.g., `Accept-Language: pt-PT`). The full quality-value chain is supported (e.g., `pt-PT,pt;q=0.9,en;q=0.8`).

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `geo_id` (`radar-get-geolocation-details.path.geo_id`; string, required) — Geolocation ID. Refer to [GeoNames](https://download.geonames.org/export/dump/readme.txt)
  - maxLength: `100` · example: `"3190509"`

## Query parameters

- `format` (`radar-get-geolocation-details.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar geolocations get <geo-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/geolocations/$GEO_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const geolocation = await client.radar.geolocations.get('3190509');

console.log(geolocation.geolocation);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
geolocation = client.radar.geolocations.get(
    geo_id="3190509",
)
print(geolocation.geolocation)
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
  geolocation, err := client.Radar.Geolocations.Get(
    context.TODO(),
    "3190509",
    radar.GeolocationGetParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", geolocation.Geolocation)
}

```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "geolocation": {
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
  },
  "success": true
}
```

- `result` (`radar-get-geolocation-details.response.200.result`; object, required)
  - `geolocation` (`radar-get-geolocation-details.response.200.result.geolocation`; object, required)
    - `geoId` (`radar-get-geolocation-details.response.200.result.geolocation.geoId`; string, required)
      - example: `"2267056"`
    - `latitude` (`radar-get-geolocation-details.response.200.result.geolocation.latitude`; string, required) — A numeric string.
      - pattern: `^-?\d+(\.\d+)?$` · example: `"10"`
    - `longitude` (`radar-get-geolocation-details.response.200.result.geolocation.longitude`; string, required) — A numeric string.
      - pattern: `^-?\d+(\.\d+)?$` · example: `"10"`
    - `name` (`radar-get-geolocation-details.response.200.result.geolocation.name`; string, required)
      - example: `"Lisbon"`
    - `parent` (`radar-get-geolocation-details.response.200.result.geolocation.parent`; object, required)
      - `geoId` (`radar-get-geolocation-details.response.200.result.geolocation.parent.geoId`; string, required)
        - example: `"2267056"`
      - `latitude` (`radar-get-geolocation-details.response.200.result.geolocation.parent.latitude`; string, required) — A numeric string.
        - pattern: `^-?\d+(\.\d+)?$` · example: `"10"`
      - `longitude` (`radar-get-geolocation-details.response.200.result.geolocation.parent.longitude`; string, required) — A numeric string.
        - pattern: `^-?\d+(\.\d+)?$` · example: `"10"`
      - `name` (`radar-get-geolocation-details.response.200.result.geolocation.parent.name`; string, required)
        - example: `"Lisbon"`
      - `parent` (`radar-get-geolocation-details.response.200.result.geolocation.parent.parent`; object, required)
        - `geoId` (`radar-get-geolocation-details.response.200.result.geolocation.parent.parent.geoId`; string, required)
          - example: `"2267056"`
        - `latitude` (`radar-get-geolocation-details.response.200.result.geolocation.parent.parent.latitude`; string, required) — A numeric string.
          - pattern: `^-?\d+(\.\d+)?$` · example: `"10"`
        - `longitude` (`radar-get-geolocation-details.response.200.result.geolocation.parent.parent.longitude`; string, required) — A numeric string.
          - pattern: `^-?\d+(\.\d+)?$` · example: `"10"`
        - `name` (`radar-get-geolocation-details.response.200.result.geolocation.parent.parent.name`; string, required)
          - example: `"Lisbon"`
        - `type` (`radar-get-geolocation-details.response.200.result.geolocation.parent.parent.type`; string, required) — The type of the geolocation.
          - one of `"CONTINENT"`, `"COUNTRY"`, `"ADM1"`
        - `code` (`radar-get-geolocation-details.response.200.result.geolocation.parent.parent.code`; string, optional)
          - example: `"PT-11"`
        - `locale` (`radar-get-geolocation-details.response.200.result.geolocation.parent.parent.locale`; string, optional) — BCP 47 locale code used for the geolocation name translation
          - example: `"pt-PT"`
      - `type` (`radar-get-geolocation-details.response.200.result.geolocation.parent.type`; string, required) — The type of the geolocation.
        - one of `"CONTINENT"`, `"COUNTRY"`, `"ADM1"`
      - `code` (`radar-get-geolocation-details.response.200.result.geolocation.parent.code`; string, optional)
        - example: `"PT-11"`
      - `locale` (`radar-get-geolocation-details.response.200.result.geolocation.parent.locale`; string, optional) — BCP 47 locale code used for the geolocation name translation
        - example: `"pt-PT"`
    - `type` (`radar-get-geolocation-details.response.200.result.geolocation.type`; string, required) — The type of the geolocation.
      - one of `"CONTINENT"`, `"COUNTRY"`, `"ADM1"`
    - `code` (`radar-get-geolocation-details.response.200.result.geolocation.code`; string, optional)
      - example: `"PT-11"`
    - `locale` (`radar-get-geolocation-details.response.200.result.geolocation.locale`; string, optional) — BCP 47 locale code used for the geolocation name translation
      - example: `"pt-PT"`
- `success` (`radar-get-geolocation-details.response.200.success`; boolean, required)
  - example: `true`

### 404

Not found.

#### Example

```json
{
  "error": "Not Found."
}
```

- `error` (`radar-get-geolocation-details.response.404.error`; string, required)
  - example: `"Not Found."`


Source: https://docs.cf-api-docs.workers.dev/api/radar/geolocations/methods/get/index.md
