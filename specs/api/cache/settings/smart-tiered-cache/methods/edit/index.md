---
title: "Patch Smart Tiered Cache setting"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Patch Smart Tiered Cache setting

Path: API Reference › Cache › Settings › Smart Tiered Cache

`PATCH /zones/{zone_id}/cache/tiered_cache_smart_topology_enable`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/cache/tiered_cache_smart_topology_enable`

Smart Tiered Cache dynamically selects the single closest upper tier for each of your website’s origins with no configuration required, using our in-house performance and routing data. Cloudflare collects latency data for each request to an origin, and uses the latency data to determine how well any upper-tier data center is connected with an origin. As a result, Cloudflare can select the data center with the lowest latency to be the upper-tier for an origin.

Accepted token permissions (at least one required): `Zone Settings Write`, `Zone Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`smart-tiered-cache-patch-smart-tiered-cache-setting.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `value` (`smart-tiered-cache-patch-smart-tiered-cache-setting.value`; string, required) — Enable or disable the Smart Tiered Cache.
  - one of `"on"`, `"off"` · example: `"on"`

## Example request

```json
{
  "value": "on"
}
```

## Code samples

### cf CLI

```cf
cf cache settings smart-tiered-cache edit \
    --value <value>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/cache/tiered_cache_smart_topology_enable \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"value":"on"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.cache.smartTieredCache.edit({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  value: 'on',
});

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.cache.smart_tiered_cache.edit(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    value="on",
)
print(response.id)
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
  response, err := client.Cache.SmartTieredCache.Edit(context.TODO(), cache.SmartTieredCacheEditParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Value: cloudflare.F(cache.SmartTieredCacheEditParamsValueOn),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ID)
}

```

### Terraform

```terraform
resource "cloudflare_tiered_cache" "example_tiered_cache" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  value = "on"
}

# Import an existing cloudflare_tiered_cache:
# terraform import cloudflare_tiered_cache.example '<zone_id>'
```

## Responses

### 200

Patch Smart Tiered Cache setting response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "editable": true,
    "id": "tiered_cache_smart_topology_enable",
    "modified_on": "2014-01-01T05:20:00.12345Z",
    "value": "on"
  }
}
```

- `errors` (`smart-tiered-cache-patch-smart-tiered-cache-setting.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`smart-tiered-cache-patch-smart-tiered-cache-setting.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`smart-tiered-cache-patch-smart-tiered-cache-setting.response.200.errors.message`; string, required)
- `messages` (`smart-tiered-cache-patch-smart-tiered-cache-setting.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`smart-tiered-cache-patch-smart-tiered-cache-setting.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`smart-tiered-cache-patch-smart-tiered-cache-setting.response.200.messages.message`; string, required)
- `success` (`smart-tiered-cache-patch-smart-tiered-cache-setting.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`smart-tiered-cache-patch-smart-tiered-cache-setting.response.200.result`; object, optional)
  - `id` (`smart-tiered-cache-patch-smart-tiered-cache-setting.response.200.result.id`; string, required) — ID of the zone setting.
    - one of `"tiered_cache_smart_topology_enable"` · example: `"tiered_cache_smart_topology_enable"`
  - `value` (`smart-tiered-cache-patch-smart-tiered-cache-setting.response.200.result.value`; string, required) — Value of the Smart Tiered Cache zone setting.
    - one of `"on"`, `"off"` · default: `"off"`
  - `modified_on` (`smart-tiered-cache-patch-smart-tiered-cache-setting.response.200.result.modified_on`; string, optional, nullable) — Last time this setting was modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

### 4XX

Patch Smart Tiered Cache setting response failure.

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

- `errors` (`smart-tiered-cache-patch-smart-tiered-cache-setting.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`smart-tiered-cache-patch-smart-tiered-cache-setting.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`smart-tiered-cache-patch-smart-tiered-cache-setting.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`smart-tiered-cache-patch-smart-tiered-cache-setting.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/cache/settings/smart-tiered-cache/methods/edit/index.md
