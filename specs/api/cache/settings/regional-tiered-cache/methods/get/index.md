---
title: "Get Regional Tiered Cache setting"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Regional Tiered Cache setting

Path: API Reference › Cache › Settings › Regional Tiered Cache

`GET /zones/{zone_id}/cache/regional_tiered_cache`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/cache/regional_tiered_cache`

Instructs Cloudflare to check a regional hub data center on the way to your upper tier. This can help improve performance for smart and custom tiered cache topologies.

Accepted token permissions (at least one required): `Zone Settings Write`, `Zone Settings Read`, `Zone Read`, `Zone Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`zone-cache-settings-get-regional-tiered-cache-setting.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf cache settings regional-tiered-cache get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/cache/regional_tiered_cache \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const regionalTieredCache = await client.cache.regionalTieredCache.get({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(regionalTieredCache.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
regional_tiered_cache = client.cache.regional_tiered_cache.get(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(regional_tiered_cache.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/cache"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  regionalTieredCache, err := client.Cache.RegionalTieredCache.Get(context.TODO(), cache.RegionalTieredCacheGetParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", regionalTieredCache.ID)
}

```

### Terraform

```terraform
resource "cloudflare_regional_tiered_cache" "example_regional_tiered_cache" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  value = "on"
}

# Import an existing cloudflare_regional_tiered_cache:
# terraform import cloudflare_regional_tiered_cache.example '<zone_id>'

data "cloudflare_regional_tiered_cache" "example_regional_tiered_cache" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

Get Regional Tiered Cache setting response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "editable": true,
    "id": "tc_regional",
    "modified_on": "2014-01-01T05:20:00.12345Z",
    "value": "on"
  }
}
```

- `errors` (`zone-cache-settings-get-regional-tiered-cache-setting.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zone-cache-settings-get-regional-tiered-cache-setting.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-cache-settings-get-regional-tiered-cache-setting.response.200.errors.message`; string, required)
- `messages` (`zone-cache-settings-get-regional-tiered-cache-setting.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zone-cache-settings-get-regional-tiered-cache-setting.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-cache-settings-get-regional-tiered-cache-setting.response.200.messages.message`; string, required)
- `success` (`zone-cache-settings-get-regional-tiered-cache-setting.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zone-cache-settings-get-regional-tiered-cache-setting.response.200.result`; object, optional) — Instructs Cloudflare to check a regional hub data center on the way to your upper tier. This can help improve performance for smart and custom tiered cache topologies.
  - `id` (`zone-cache-settings-get-regional-tiered-cache-setting.response.200.result.id`; string, required) — ID of the zone setting.
    - one of `"tc_regional"` · example: `"tc_regional"`
  - `value` (`zone-cache-settings-get-regional-tiered-cache-setting.response.200.result.value`; string, required) — Value of the Regional Tiered Cache zone setting.
    - one of `"on"`, `"off"` · default: `"off"`
  - `modified_on` (`zone-cache-settings-get-regional-tiered-cache-setting.response.200.result.modified_on`; string, optional, nullable) — Last time this setting was modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

### 4XX

Get Regional Tiered Cache setting response failure.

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

- `errors` (`zone-cache-settings-get-regional-tiered-cache-setting.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zone-cache-settings-get-regional-tiered-cache-setting.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zone-cache-settings-get-regional-tiered-cache-setting.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zone-cache-settings-get-regional-tiered-cache-setting.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/cache/settings/regional-tiered-cache/methods/get/index.md
