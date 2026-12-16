---
title: "Create Zone Hold"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Zone Hold

Path: API Reference › Zones › Holds

`POST /zones/{zone_id}/hold`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/hold`

Enforce a zone hold on the zone, blocking the creation and activation of zones with this zone's hostname.
Zone holds cannot be enabled on CDN-only zones.

Accepted token permissions (at least one required): `Zone Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`zones-0-hold-post.path.zone_id`; string, required) — Zone ID
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `include_subdomains` (`zones-0-hold-post.query.include_subdomains`; boolean, optional) — If provided, the zone hold will extend to block any subdomain of the given zone, as well as SSL4SaaS Custom Hostnames. For example, a zone hold on a zone with the hostname 'example.com' and include_subdomains=true will block 'example.com', 'staging.example.com', 'api.staging.example.com', etc.
  - example: `true`

## Code samples

### cf CLI

```cf
cf zones holds create
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/zones/$ZONE_ID/hold \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const zoneHold = await client.zones.holds.create({ zone_id: '023e105f4ecef8ad9ca31a8372d0c353' });

console.log(zoneHold.hold);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
zone_hold = client.zones.holds.create(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(zone_hold.hold)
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
  zoneHold, err := client.Zones.Holds.New(context.TODO(), zones.HoldNewParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", zoneHold.Hold)
}

```

### Terraform

```terraform
resource "cloudflare_zone_hold" "example_zone_hold" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
}

# Import an existing cloudflare_zone_hold:
# terraform import cloudflare_zone_hold.example '<zone_id>'
```

## Responses

### 200

Successful Response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "hold": true,
    "hold_after": "2023-01-31T15:56:36+00:00",
    "include_subdomains": true
  },
  "success": true
}
```

- `errors` (`zones-0-hold-post.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zones-0-hold-post.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zones-0-hold-post.response.200.errors.message`; string, required)
- `messages` (`zones-0-hold-post.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zones-0-hold-post.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zones-0-hold-post.response.200.messages.message`; string, required)
- `result` (`zones-0-hold-post.response.200.result`; object, required)
  - `hold` (`zones-0-hold-post.response.200.result.hold`; boolean, optional)
    - example: `true`
  - `hold_after` (`zones-0-hold-post.response.200.result.hold_after`; string, optional)
    - example: `"2023-01-31T15:56:36+00:00"`
  - `include_subdomains` (`zones-0-hold-post.response.200.result.include_subdomains`; boolean, optional)
    - example: `true`
- `success` (`zones-0-hold-post.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Client Error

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
  "result": null,
  "success": false
}
```

- `errors` (`zones-0-hold-post.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zones-0-hold-post.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zones-0-hold-post.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zones-0-hold-post.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zones/holds/methods/create/index.md
