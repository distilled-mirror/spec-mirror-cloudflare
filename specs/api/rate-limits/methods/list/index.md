---
title: "List rate limits"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List rate limits

> **Deprecated.**

Path: API Reference › Rate Limits

`GET /zones/{zone_id}/rate_limits`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/rate_limits`

**Deprecated**: This endpoint returns 410 Gone. Please use the Rulesets API instead.

Accepted token permissions (at least one required): `Firewall Services Write`, `Firewall Services Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`rate-limits-for-a-zone-list-rate-limits.path.zone_id`; string, required) — Defines an identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`rate-limits-for-a-zone-list-rate-limits.query.page`; number, optional) — Defines the page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`rate-limits-for-a-zone-list-rate-limits.query.per_page`; number, optional) — Defines the maximum number of results per page. You can only set the value to `1` or to a multiple of 5 such as `5`, `10`, `15`, or `20`.
  - maximum: `1000` · minimum: `1` · default: `20`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/rate_limits \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

await client.rateLimits.list({ zone_id: '023e105f4ecef8ad9ca31a8372d0c353' });
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
client.rate_limits.list(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
```

### Go

```go
package main

import (
  "context"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/rate_limits"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  err := client.RateLimits.List(context.TODO(), rate_limits.RateLimitListParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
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

- `message` (`rate-limits-for-a-zone-list-rate-limits.response.410.message`; string, required)
  - one of `"This API has been deprecated. Please use the Rulesets API instead."` · example: `"This API has been deprecated. Please use the Rulesets API instead."`


Source: https://docs.cf-api-docs.workers.dev/api/rate-limits/methods/list/index.md
