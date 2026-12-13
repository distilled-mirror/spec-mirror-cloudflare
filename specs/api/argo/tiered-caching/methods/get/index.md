---
title: "Get Tiered Cache"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Tiered Cache

Path: API Reference › Argo › Tiered Caching

`GET /zones/{zone_id}/argo/tiered_caching`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/argo/tiered_caching`

Retrieves whether Tiered Cache is enabled for a zone. Tiered Cache reduces origin traffic by serving lower-tier cache misses from upper-tier data centers before requesting content from your origin.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`tiered-caching-get-tiered-caching-setting.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf argo tiered-caching get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/argo/tiered_caching \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const tieredCaching = await client.argo.tieredCaching.get({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(tieredCaching.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
tiered_caching = client.argo.tiered_caching.get(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(tiered_caching.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/argo"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  tieredCaching, err := client.Argo.TieredCaching.Get(context.TODO(), argo.TieredCachingGetParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", tieredCaching.ID)
}

```

### Terraform

```terraform
resource "cloudflare_argo_tiered_caching" "example_argo_tiered_caching" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  value = "on"
}

# Import an existing cloudflare_argo_tiered_caching:
# terraform import cloudflare_argo_tiered_caching.example '<zone_id>'

data "cloudflare_argo_tiered_caching" "example_argo_tiered_caching" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

Get Tiered Caching setting response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "editable": true,
    "id": "tiered_caching",
    "modified_on": "2014-01-01T05:20:00.12345Z",
    "value": "on"
  }
}
```

- `errors` (`tiered-caching-get-tiered-caching-setting.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`tiered-caching-get-tiered-caching-setting.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`tiered-caching-get-tiered-caching-setting.response.200.errors.message`; string, required)
- `messages` (`tiered-caching-get-tiered-caching-setting.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`tiered-caching-get-tiered-caching-setting.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`tiered-caching-get-tiered-caching-setting.response.200.messages.message`; string, required)
- `success` (`tiered-caching-get-tiered-caching-setting.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`tiered-caching-get-tiered-caching-setting.response.200.result`; object, optional)
  - `id` (`tiered-caching-get-tiered-caching-setting.response.200.result.id`; string, required) — ID of the zone setting.
    - one of `"tiered_caching"` · example: `"tiered_caching"`
  - `value` (`tiered-caching-get-tiered-caching-setting.response.200.result.value`; string, required) — Value of the Tiered Cache zone setting.
    - one of `"on"`, `"off"` · default: `"off"`
  - `modified_on` (`tiered-caching-get-tiered-caching-setting.response.200.result.modified_on`; string, optional, nullable) — Last time this setting was modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

### 4XX

Get Tiered Caching setting response failure.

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

- `errors` (`tiered-caching-get-tiered-caching-setting.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`tiered-caching-get-tiered-caching-setting.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`tiered-caching-get-tiered-caching-setting.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`tiered-caching-get-tiered-caching-setting.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/argo/tiered-caching/methods/get/index.md
