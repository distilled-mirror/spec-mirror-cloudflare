---
title: "Delete Zone"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Zone

Path: API Reference › Zones

`DELETE /zones/{zone_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}`

Deletes an existing zone.

Accepted token permissions (at least one required): `Zone Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`zones-0-delete.path.zone_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf zones delete
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/zones/$ZONE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const zone = await client.zones.delete({ zone_id: '023e105f4ecef8ad9ca31a8372d0c353' });

console.log(zone.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
zone = client.zones.delete(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(zone.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zones"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  zone, err := client.Zones.Delete(context.TODO(), zones.ZoneDeleteParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", zone.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zone" "example_zone" {
  account = {
    id = "023e105f4ecef8ad9ca31a8372d0c353"
  }
  name = "example.com"
  type = "full"
}

# Import an existing cloudflare_zone:
# terraform import cloudflare_zone.example '<zone_id>'
```

## Responses

### 200

Delete Zone response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "023e105f4ecef8ad9ca31a8372d0c353"
  }
}
```

- `errors` (`zones-0-delete.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zones-0-delete.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zones-0-delete.response.200.errors.message`; string, required)
- `messages` (`zones-0-delete.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zones-0-delete.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zones-0-delete.response.200.messages.message`; string, required)
- `success` (`zones-0-delete.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`zones-0-delete.response.200.result`; object, optional, nullable)
  - `id` (`zones-0-delete.response.200.result.id`; string, required) — Identifier
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

### 4XX

Delete Zone response failure.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": {},
  "success": false
}
```

- `errors` (`zones-0-delete.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zones-0-delete.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zones-0-delete.response.4XX.result`; object, required, nullable)
- `success` (`zones-0-delete.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zones/methods/delete/index.md
