---
title: "Get Cache Reserve setting"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Cache Reserve setting

Path: API Reference › Cache › Settings › Reserve

`GET /zones/{zone_id}/cache/cache_reserve`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/cache/cache_reserve`

Increase cache lifetimes by automatically storing all cacheable files into Cloudflare's persistent object storage buckets. Requires Cache Reserve subscription. Note: using Tiered Cache with Cache Reserve is highly recommended to reduce Reserve operations costs. See the [developer docs](https://developers.cloudflare.com/cache/about/cache-reserve) for more information.

Accepted token permissions (at least one required): `Zone Settings Write`, `Zone Settings Read`, `Zone Read`, `Zone Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`zone-cache-settings-get-cache-reserve-setting.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf cache settings reserve get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/cache/cache_reserve \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const cacheReserve = await client.cache.cacheReserve.get({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(cacheReserve.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
cache_reserve = client.cache.cache_reserve.get(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(cache_reserve.id)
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
  cacheReserve, err := client.Cache.CacheReserve.Get(context.TODO(), cache.CacheReserveGetParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", cacheReserve.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zone_cache_reserve" "example_zone_cache_reserve" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  value = "on"
}

# Import an existing cloudflare_zone_cache_reserve:
# terraform import cloudflare_zone_cache_reserve.example '<zone_id>'

data "cloudflare_zone_cache_reserve" "example_zone_cache_reserve" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

Get Cache Reserve setting response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "editable": true,
    "id": "cache_reserve",
    "value": "off"
  },
  "success": true
}
```

- `errors` (`zone-cache-settings-get-cache-reserve-setting.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zone-cache-settings-get-cache-reserve-setting.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-cache-settings-get-cache-reserve-setting.response.200.errors.message`; string, required)
- `messages` (`zone-cache-settings-get-cache-reserve-setting.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zone-cache-settings-get-cache-reserve-setting.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-cache-settings-get-cache-reserve-setting.response.200.messages.message`; string, required)
- `success` (`zone-cache-settings-get-cache-reserve-setting.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zone-cache-settings-get-cache-reserve-setting.response.200.result`; object, optional) — Increase cache lifetimes by automatically storing all cacheable files into Cloudflare's persistent object storage buckets. Requires Cache Reserve subscription. Note: using Tiered Cache with Cache Reserve is highly recommended to reduce Reserve operations costs. See the [developer docs](https://developers.cloudflare.com/cache/about/cache-reserve) for more information.
  - `id` (`zone-cache-settings-get-cache-reserve-setting.response.200.result.id`; string, required) — ID of the zone setting.
    - one of `"cache_reserve"` · example: `"cache_reserve"`
  - `value` (`zone-cache-settings-get-cache-reserve-setting.response.200.result.value`; string, required) — Value of the Cache Reserve zone setting.
    - one of `"on"`, `"off"` · default: `"off"`
  - `modified_on` (`zone-cache-settings-get-cache-reserve-setting.response.200.result.modified_on`; string, optional, nullable) — Last time this setting was modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

### 4XX

Get Cache Reserve setting response failure.

#### Example

```json
{
  "errors": [
    {
      "code": 12345,
      "message": "Some error message"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`zone-cache-settings-get-cache-reserve-setting.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zone-cache-settings-get-cache-reserve-setting.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zone-cache-settings-get-cache-reserve-setting.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zone-cache-settings-get-cache-reserve-setting.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/cache/settings/reserve/methods/get/index.md
