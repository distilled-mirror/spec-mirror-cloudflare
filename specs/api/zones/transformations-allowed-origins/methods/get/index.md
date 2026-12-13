---
title: "Get Image Transformations Allowed Origins setting"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Image Transformations Allowed Origins setting

Path: API Reference › Zones › Transformations Allowed Origins

`GET /zones/{zone_id}/settings/transformations_allowed_origins`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/settings/transformations_allowed_origins`

Media Transformations Allowed Origins restricts transformations for images and video served through
Cloudflare's network to requests originating from specified domains. Refer to the
Image Transformations and Video Transformations documentation for more information.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Zone Settings Write`, `Zone Settings Read`, `Workers Routes Write`, `Workers Routes Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`zone-settings-get-transformations-allowed-origins-setting.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf zones transformations-allowed-origins get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/settings/transformations_allowed_origins \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const transformationsAllowedOrigins = await client.zones.transformationsAllowedOrigins.get({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(transformationsAllowedOrigins.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
transformations_allowed_origins = client.zones.transformations_allowed_origins.get(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(transformations_allowed_origins.id)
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
  transformationsAllowedOrigins, err := client.Zones.TransformationsAllowedOrigins.Get(context.TODO(), zones.TransformationsAllowedOriginGetParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", transformationsAllowedOrigins.ID)
}

```

## Responses

### 200

Get Image Transformations Allowed Origins setting response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "image_resizing_allowed_origins",
    "value": "example.com,cdn.example.com"
  }
}
```

- `errors` (`zone-settings-get-transformations-allowed-origins-setting.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zone-settings-get-transformations-allowed-origins-setting.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-settings-get-transformations-allowed-origins-setting.response.200.errors.message`; string, required)
- `messages` (`zone-settings-get-transformations-allowed-origins-setting.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zone-settings-get-transformations-allowed-origins-setting.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-settings-get-transformations-allowed-origins-setting.response.200.messages.message`; string, required)
- `success` (`zone-settings-get-transformations-allowed-origins-setting.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`zone-settings-get-transformations-allowed-origins-setting.response.200.result`; object, optional) — Controls which origins are allowed to request image and video transformations.
  - `editable` (`zone-settings-get-transformations-allowed-origins-setting.response.200.result.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
    - one of `true`, `false`
  - `id` (`zone-settings-get-transformations-allowed-origins-setting.response.200.result.id`; string, optional) — ID of the zone setting.
    - one of `"image_resizing_allowed_origins"` · example: `"image_resizing_allowed_origins"`
  - `modified_on` (`zone-settings-get-transformations-allowed-origins-setting.response.200.result.modified_on`; string, optional, nullable) — last time this setting was modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `value` (`zone-settings-get-transformations-allowed-origins-setting.response.200.result.value`; string, optional) — Comma-separated list of allowed origin domains for image and video transformations. Use "*" to allow all origins (default).
    - example: `"example.com,cdn.example.com"`

### 4XX

Get Image Transformations Allowed Origins setting response failure.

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

- `errors` (`zone-settings-get-transformations-allowed-origins-setting.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zone-settings-get-transformations-allowed-origins-setting.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zone-settings-get-transformations-allowed-origins-setting.response.4XX.result`; object, required, nullable)
- `success` (`zone-settings-get-transformations-allowed-origins-setting.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zones/transformations-allowed-origins/methods/get/index.md
