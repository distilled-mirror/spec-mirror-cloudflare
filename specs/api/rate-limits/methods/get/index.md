---
title: "Get a rate limit"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a rate limit

> **Deprecated.**

Path: API Reference › Rate Limits

`GET /zones/{zone_id}/rate_limits/{rate_limit_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/rate_limits/{rate_limit_id}`

**Deprecated**: This endpoint returns 410 Gone. Please use the Rulesets API instead.

Accepted token permissions (at least one required): `Firewall Services Write`, `Firewall Services Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `rate_limit_id` (`rate-limits-for-a-zone-get-a-rate-limit.path.rate_limit_id`; string, required) — Defines the unique identifier of the rate limit.
  - maxLength: `32` · example: `"372e67954025e0ba6aaa6d586b9e0b59"`
- `zone_id` (`rate-limits-for-a-zone-get-a-rate-limit.path.zone_id`; string, required) — Defines an identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/rate_limits/$RATE_LIMIT_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

await client.rateLimits.get('372e67954025e0ba6aaa6d586b9e0b59', {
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
client.rate_limits.get(
    rate_limit_id="372e67954025e0ba6aaa6d586b9e0b59",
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
  err := client.RateLimits.Get(
    context.TODO(),
    "372e67954025e0ba6aaa6d586b9e0b59",
    rate_limits.RateLimitGetParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
}

```

### Terraform

```terraform
resource "cloudflare_rate_limit" "example_rate_limit" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  action = {
    mode = "challenge"
    response = {
      body = "<error>This request has been rate-limited.</error>"
      content_type = "text/xml"
    }
    timeout = 86400
  }
  match = {
    headers = [{
      name = "Cf-Cache-Status"
      op = "ne"
      value = "HIT"
    }]
    request = {
      methods = ["GET", "POST"]
      schemes = ["HTTP", "HTTPS"]
      url = "*.example.org/path*"
    }
    response = {
      origin_traffic = true
    }
  }
  period = 900
  threshold = 60
}

# Import an existing cloudflare_rate_limit:
# terraform import cloudflare_rate_limit.example '<zone_id>/<rate_limit_id>'

data "cloudflare_rate_limit" "example_rate_limit" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  rate_limit_id = "372e67954025e0ba6aaa6d586b9e0b59"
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

- `message` (`rate-limits-for-a-zone-get-a-rate-limit.response.410.message`; string, required)
  - one of `"This API has been deprecated. Please use the Rulesets API instead."` · example: `"This API has been deprecated. Please use the Rulesets API instead."`


Source: https://docs.cf-api-docs.workers.dev/api/rate-limits/methods/get/index.md
