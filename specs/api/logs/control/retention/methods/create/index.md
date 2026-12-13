---
title: "Update log retention flag"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update log retention flag

> **Deprecated.**

Path: API Reference › Logs › Control › Retention

`POST /zones/{zone_id}/logs/control/retention/flag`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/logs/control/retention/flag`

Updates log retention flag for Logpull API.

Accepted token permissions (at least one required): `Observability Write`, `Logs Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`post-zones-zone_id-logs-control-retention-flag.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `flag` (`post-zones-zone_id-logs-control-retention-flag.flag`; boolean, optional) — The log retention flag for Logpull API.
  - example: `true`

## Example request

```json
{
  "flag": true
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/zones/$ZONE_ID/logs/control/retention/flag \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"flag":true}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const retention = await client.logs.control.retention.create({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(retention.flag);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
retention = client.logs.control.retention.create(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(retention.flag)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/logs"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  retention, err := client.Logs.Control.Retention.New(context.TODO(), logs.ControlRetentionNewParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", retention.Flag)
}

```

### Terraform

```terraform
resource "cloudflare_logpull_retention" "example_logpull_retention" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  flag = true
}

# Import an existing cloudflare_logpull_retention:
# terraform import cloudflare_logpull_retention.example '<zone_id>'
```

## Responses

### 200

Update log retention flag response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "flag": true
  }
}
```

- `errors` (`post-zones-zone_id-logs-control-retention-flag.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`post-zones-zone_id-logs-control-retention-flag.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`post-zones-zone_id-logs-control-retention-flag.response.200.errors.message`; string, required)
  - `documentation_url` (`post-zones-zone_id-logs-control-retention-flag.response.200.errors.documentation_url`; string, optional)
  - `source` (`post-zones-zone_id-logs-control-retention-flag.response.200.errors.source`; object, optional)
    - `pointer` (`post-zones-zone_id-logs-control-retention-flag.response.200.errors.source.pointer`; string, optional)
- `messages` (`post-zones-zone_id-logs-control-retention-flag.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`post-zones-zone_id-logs-control-retention-flag.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`post-zones-zone_id-logs-control-retention-flag.response.200.messages.message`; string, required)
  - `documentation_url` (`post-zones-zone_id-logs-control-retention-flag.response.200.messages.documentation_url`; string, optional)
  - `source` (`post-zones-zone_id-logs-control-retention-flag.response.200.messages.source`; object, optional)
    - `pointer` (`post-zones-zone_id-logs-control-retention-flag.response.200.messages.source.pointer`; string, optional)
- `success` (`post-zones-zone_id-logs-control-retention-flag.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`post-zones-zone_id-logs-control-retention-flag.response.200.result`; object, optional, nullable)
  - `flag` (`post-zones-zone_id-logs-control-retention-flag.response.200.result.flag`; boolean, optional) — The log retention flag for Logpull API.
    - example: `true`

### 4XX

Update log retention flag response failure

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

- `errors` (`post-zones-zone_id-logs-control-retention-flag.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`post-zones-zone_id-logs-control-retention-flag.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`post-zones-zone_id-logs-control-retention-flag.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`post-zones-zone_id-logs-control-retention-flag.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/logs/control/retention/methods/create/index.md
