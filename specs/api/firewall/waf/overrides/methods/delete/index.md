---
title: "Delete a WAF override"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a WAF override

> **Deprecated.**

Path: API Reference › Firewall › WAF › Overrides

`DELETE /zones/{zone_id}/firewall/waf/overrides/{overrides_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/firewall/waf/overrides/{overrides_id}`

**This endpoint has been deprecated and returns 410 Gone. Please use the [Rulesets API](https://developers.cloudflare.com/ruleset-engine/) instead.**

Previously deleted an existing URI-based WAF override.

Accepted token permissions (at least one required): `Zone Settings Write`, `Workers Routes Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `overrides_id` (`waf-overrides-delete-a-waf-override.path.overrides_id`; string, required) — The unique identifier of the WAF override.
  - maxLength: `32` · example: `"de677e5818985db1285d0e80225f06e5"`
- `zone_id` (`waf-overrides-delete-a-waf-override.path.zone_id`; string, required) — Defines an identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/zones/$ZONE_ID/firewall/waf/overrides/$OVERRIDES_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

await client.firewall.waf.overrides.delete('de677e5818985db1285d0e80225f06e5', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
client.firewall.waf.overrides.delete(
    overrides_id="de677e5818985db1285d0e80225f06e5",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  err := client.Firewall.WAF.Overrides.Delete(
    context.TODO(),
    "de677e5818985db1285d0e80225f06e5",
    firewall.WAFOverrideDeleteParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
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

- `message` (`waf-overrides-delete-a-waf-override.response.410.message`; string, required)
  - one of `"This API has been deprecated. Please use the Rulesets API instead."` · example: `"This API has been deprecated. Please use the Rulesets API instead."`


Source: https://docs.cf-api-docs.workers.dev/api/firewall/waf/overrides/methods/delete/index.md
