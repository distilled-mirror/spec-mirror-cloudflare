---
title: "List locations"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List locations

Path: API Reference › Radar › Entities › Locations

`GET /radar/entities/locations`

URL: `https://api.cloudflare.com/client/v4/radar/entities/locations`

Retrieves a list of locations.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `limit` (`radar-get-entities-locations.query.limit`; integer, optional) — Limits the number of objects returned in the response.
  - minimum: `0` · default: `5` · example: `5`
- `offset` (`radar-get-entities-locations.query.offset`; integer, optional) — Skips the specified number of objects before fetching the results.
  - minimum: `0` · example: `0`
- `location` (`radar-get-entities-locations.query.location`; string, optional) — Filters results by location. Specify a comma-separated list of alpha-2 location codes.
  - example: `"US,CA"`
- `region` (`radar-get-entities-locations.query.region`; string, optional) — Filters results by region.
  - maxLength: `100` · example: `"Middle East"`
- `subregion` (`radar-get-entities-locations.query.subregion`; string, optional) — Filters results by subregion.
  - maxLength: `100` · example: `"Southern Europe"`
- `continent` (`radar-get-entities-locations.query.continent`; string, optional) — Filters results by continent code.
  - one of `"AF"`, `"AS"`, `"EU"`, `"NA"`, `"OC"`, `"SA"` · example: `"EU"`
- `format` (`radar-get-entities-locations.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar entities locations list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/entities/locations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const locations = await client.radar.entities.locations.list();

console.log(locations.locations);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
locations = client.radar.entities.locations.list()
print(locations.locations)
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
  locations, err := client.Radar.Entities.Locations.List(context.TODO(), radar.EntityLocationListParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", locations.Locations)
}

```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "locations": [
      {
        "alpha2": "AF",
        "continent": "AS",
        "latitude": "10",
        "longitude": "10",
        "name": "Afghanistan",
        "region": "Middle East",
        "subregion": "Southern Asia"
      }
    ]
  },
  "success": true
}
```

- `result` (`radar-get-entities-locations.response.200.result`; object, required)
  - `locations` (`radar-get-entities-locations.response.200.result.locations`; array of object, required)
    - `alpha2` (`radar-get-entities-locations.response.200.result.locations.alpha2`; string, required)
      - example: `"AF"`
    - `continent` (`radar-get-entities-locations.response.200.result.locations.continent`; string, required)
      - example: `"AS"`
    - `latitude` (`radar-get-entities-locations.response.200.result.locations.latitude`; string, required) — A numeric string.
      - pattern: `^-?\d+(\.\d+)?$` · example: `"10"`
    - `longitude` (`radar-get-entities-locations.response.200.result.locations.longitude`; string, required) — A numeric string.
      - pattern: `^-?\d+(\.\d+)?$` · example: `"10"`
    - `name` (`radar-get-entities-locations.response.200.result.locations.name`; string, required)
      - example: `"Afghanistan"`
    - `region` (`radar-get-entities-locations.response.200.result.locations.region`; string, required)
      - example: `"Middle East"`
    - `subregion` (`radar-get-entities-locations.response.200.result.locations.subregion`; string, required)
      - example: `"Southern Asia"`
- `success` (`radar-get-entities-locations.response.200.success`; boolean, required)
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

- `errors` (`radar-get-entities-locations.response.400.errors`; array of object, required)
  - `message` (`radar-get-entities-locations.response.400.errors.message`; string, required)
- `result` (`radar-get-entities-locations.response.400.result`; object, required)
- `success` (`radar-get-entities-locations.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/entities/locations/methods/list/index.md
