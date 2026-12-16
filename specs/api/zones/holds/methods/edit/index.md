---
title: "Update Zone Hold"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Zone Hold

Path: API Reference › Zones › Holds

`PATCH /zones/{zone_id}/hold`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/hold`

Update the `hold_after` and/or `include_subdomains` values on an existing zone hold.
The hold is enabled if the `hold_after` date-time value is in the past.
Existing zone holds can be removed from CDN-only zones by setting `hold_after` to `null`.
Other zone hold updates cannot be made on CDN-only zones.
Active holds are automatically disabled when a zone transitions to CDN-only mode.

Accepted token permissions (at least one required): `Zone Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`zones-0-hold-patch.path.zone_id`; string, required) — Zone ID
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `hold_after` (`zones-0-hold-patch.hold_after`; string, optional, nullable) — If `hold_after` is provided and future-dated, the hold will be temporarily disabled, then automatically re-enabled by the system at the time specified in this RFC3339-formatted timestamp. A past-dated `hold_after` value will have no effect on an existing, enabled hold. Providing an empty string will set its value to the current time. Providing `null` will disable the hold indefinitely.
  - default: `""` · example: `"2023-01-31T15:56:36+00:00"`
- `include_subdomains` (`zones-0-hold-patch.include_subdomains`; boolean, optional) — If `true`, the zone hold will extend to block any subdomain of the given zone, as well as SSL4SaaS Custom Hostnames. For example, a zone hold on a zone with the hostname 'example.com' and include_subdomains=true will block 'example.com', 'staging.example.com', 'api.staging.example.com', etc.
  - default: `false` · example: `true`

## Example request

```json
{
  "hold_after": "2023-01-31T15:56:36+00:00",
  "include_subdomains": true
}
```

## Code samples

### cf CLI

```cf
cf zones holds edit
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/hold \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"hold_after":"2023-01-31T15:56:36+00:00","include_subdomains":true}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const zoneHold = await client.zones.holds.edit({ zone_id: '023e105f4ecef8ad9ca31a8372d0c353' });

console.log(zoneHold.hold);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
zone_hold = client.zones.holds.edit(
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
  zoneHold, err := client.Zones.Holds.Edit(context.TODO(), zones.HoldEditParams{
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
    "hold": false,
    "hold_after": "string",
    "include_subdomains": false
  },
  "success": true
}
```

- `errors` (`zones-0-hold-patch.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zones-0-hold-patch.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zones-0-hold-patch.response.200.errors.message`; string, required)
- `messages` (`zones-0-hold-patch.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zones-0-hold-patch.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zones-0-hold-patch.response.200.messages.message`; string, required)
- `result` (`zones-0-hold-patch.response.200.result`; object, required)
  - `hold` (`zones-0-hold-patch.response.200.result.hold`; boolean, optional)
    - example: `false`
  - `hold_after` (`zones-0-hold-patch.response.200.result.hold_after`; string, optional)
  - `include_subdomains` (`zones-0-hold-patch.response.200.result.include_subdomains`; boolean, optional)
    - example: `false`
- `success` (`zones-0-hold-patch.response.200.success`; boolean, required) — Whether the API call was successful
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

- `errors` (`zones-0-hold-patch.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zones-0-hold-patch.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zones-0-hold-patch.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zones-0-hold-patch.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zones/holds/methods/edit/index.md
