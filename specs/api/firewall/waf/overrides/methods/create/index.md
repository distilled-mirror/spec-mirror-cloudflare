---
title: "Create a WAF override"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a WAF override

> **Deprecated.**

Path: API Reference › Firewall › WAF › Overrides

`POST /zones/{zone_id}/firewall/waf/overrides`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/firewall/waf/overrides`

**This endpoint has been deprecated and returns 410 Gone. Please use the [Rulesets API](https://developers.cloudflare.com/ruleset-engine/) instead.**

Previously created a URI-based WAF override for a zone.

Accepted token permissions (at least one required): `Zone Settings Write`, `Workers Routes Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`waf-overrides-create-a-waf-override.path.zone_id`; string, required) — Defines an identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `urls` (`waf-overrides-create-a-waf-override.urls`; array of string, required) — The URLs to include in the current WAF override. You can use wildcards. Each entered URL will be escaped before use, which means you can only use simple wildcard patterns.

## Example request

```json
{
  "urls": [
    "shop.example.com/*"
  ]
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/zones/$ZONE_ID/firewall/waf/overrides \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"urls":["shop.example.com/*"]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

await client.firewall.waf.overrides.create({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  urls: ['shop.example.com/*'],
});
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
client.firewall.waf.overrides.create(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    urls=["shop.example.com/*"],
)
```

### Go

```go
package main

import (
  "context"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/firewall"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  err := client.Firewall.WAF.Overrides.New(context.TODO(), firewall.WAFOverrideNewParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    URLs: cloudflare.F([]firewall.OverrideURLParam{"shop.example.com/*"}),
  })
  if err != nil {
    panic(err.Error())
  }
}

```

## Responses

### 410

This API has been deprecated.

#### Example

```json
{
  "message": "This API has been deprecated. Please use the Rulesets API instead."
}
```

- `message` (`waf-overrides-create-a-waf-override.response.410.message`; string, required)
  - one of `"This API has been deprecated. Please use the Rulesets API instead."` · example: `"This API has been deprecated. Please use the Rulesets API instead."`


Source: https://docs.cf-api-docs.workers.dev/api/firewall/waf/overrides/methods/create/index.md
