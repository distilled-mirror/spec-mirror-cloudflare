---
title: "Get location details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get location details

Path: API Reference › Radar › Entities › Locations

`GET /radar/entities/locations/{location}`

URL: `https://api.cloudflare.com/client/v4/radar/entities/locations/{location}`

Retrieves the requested location information. (A confidence level below `5` indicates a low level of confidence in the traffic data - normally this happens because Cloudflare has a small amount of traffic from/to this location).

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `location` (`radar-get-entities-location-by-alpha2.path.location`; string, required) — Location alpha-2 code.
  - maxLength: `2` · minLength: `2` · example: `"US"`

## Query parameters

- `format` (`radar-get-entities-location-by-alpha2.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar entities locations get <location>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/entities/locations/$LOCATION \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const location = await client.radar.entities.locations.get('US');

console.log(location.location);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
location = client.radar.entities.locations.get(
    location="US",
)
print(location.location)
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
  location, err := client.Radar.Entities.Locations.Get(
    context.TODO(),
    "US",
    radar.EntityLocationGetParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", location.Location)
}

```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "location": {
      "alpha2": "AF",
      "confidenceLevel": 5,
      "continent": "AS",
      "latitude": "10",
      "longitude": "10",
      "name": "Afghanistan",
      "region": "Middle East",
      "subregion": "Southern Asia"
    }
  },
  "success": true
}
```

- `result` (`radar-get-entities-location-by-alpha2.response.200.result`; object, required)
  - `location` (`radar-get-entities-location-by-alpha2.response.200.result.location`; object, required)
    - `alpha2` (`radar-get-entities-location-by-alpha2.response.200.result.location.alpha2`; string, required)
      - example: `"AF"`
    - `confidenceLevel` (`radar-get-entities-location-by-alpha2.response.200.result.location.confidenceLevel`; integer, required)
      - example: `5`
    - `continent` (`radar-get-entities-location-by-alpha2.response.200.result.location.continent`; string, required)
      - example: `"AS"`
    - `latitude` (`radar-get-entities-location-by-alpha2.response.200.result.location.latitude`; string, required) — A numeric string.
      - pattern: `^-?\d+(\.\d+)?$` · example: `"10"`
    - `longitude` (`radar-get-entities-location-by-alpha2.response.200.result.location.longitude`; string, required) — A numeric string.
      - pattern: `^-?\d+(\.\d+)?$` · example: `"10"`
    - `name` (`radar-get-entities-location-by-alpha2.response.200.result.location.name`; string, required)
      - example: `"Afghanistan"`
    - `region` (`radar-get-entities-location-by-alpha2.response.200.result.location.region`; string, required)
      - example: `"Middle East"`
    - `subregion` (`radar-get-entities-location-by-alpha2.response.200.result.location.subregion`; string, required)
      - example: `"Southern Asia"`
- `success` (`radar-get-entities-location-by-alpha2.response.200.success`; boolean, required)
  - example: `true`

### 404

Not found.

#### Example

```json
{
  "error": "Not Found."
}
```

- `error` (`radar-get-entities-location-by-alpha2.response.404.error`; string, required)
  - example: `"Not Found."`


Source: https://docs.cf-api-docs.workers.dev/api/radar/entities/locations/methods/get/index.md
