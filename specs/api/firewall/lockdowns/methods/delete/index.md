---
title: "Delete a Zone Lockdown rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a Zone Lockdown rule

Path: API Reference › Firewall › Lockdowns

`DELETE /zones/{zone_id}/firewall/lockdowns/{lock_downs_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/firewall/lockdowns/{lock_downs_id}`

Deletes an existing Zone Lockdown rule.

Accepted token permissions (at least one required): `Firewall Services Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `lock_downs_id` (`zone-lockdown-delete-a-zone-lockdown-rule.path.lock_downs_id`; string, required) — The unique identifier of the Zone Lockdown rule.
  - maxLength: `32` · example: `"372e67954025e0ba6aaa6d586b9e0b59"`
- `zone_id` (`zone-lockdown-delete-a-zone-lockdown-rule.path.zone_id`; string, required) — Defines an identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf firewall lockdowns delete <lock-downs-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/zones/$ZONE_ID/firewall/lockdowns/$LOCK_DOWNS_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const lockdown = await client.firewall.lockdowns.delete('372e67954025e0ba6aaa6d586b9e0b59', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(lockdown.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
lockdown = client.firewall.lockdowns.delete(
    lock_downs_id="372e67954025e0ba6aaa6d586b9e0b59",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(lockdown.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/firewall"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  lockdown, err := client.Firewall.Lockdowns.Delete(
    context.TODO(),
    "372e67954025e0ba6aaa6d586b9e0b59",
    firewall.LockdownDeleteParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", lockdown.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zone_lockdown" "example_zone_lockdown" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  configurations = [{
    target = "ip"
    value = "198.51.100.4"
  }]
  urls = ["shop.example.com/*"]
  description = "Prevent multiple login failures to mitigate brute force attacks"
  paused = false
  priority = 5
}

# Import an existing cloudflare_zone_lockdown:
# terraform import cloudflare_zone_lockdown.example '<zone_id>/<lock_downs_id>'
```

## Responses

### 200

Delete a Zone Lockdown rule response

#### Example

```json
{
  "result": {
    "id": "372e67954025e0ba6aaa6d586b9e0b59"
  }
}
```

- `result` (`zone-lockdown-delete-a-zone-lockdown-rule.response.200.result`; object, optional)
  - `id` (`zone-lockdown-delete-a-zone-lockdown-rule.response.200.result.id`; string, optional) — The unique identifier of the Zone Lockdown rule.
    - maxLength: `32` · example: `"372e67954025e0ba6aaa6d586b9e0b59"`

### 4XX

Delete a Zone Lockdown rule response failure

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

- `errors` (`zone-lockdown-delete-a-zone-lockdown-rule.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zone-lockdown-delete-a-zone-lockdown-rule.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zone-lockdown-delete-a-zone-lockdown-rule.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zone-lockdown-delete-a-zone-lockdown-rule.response.4XX.success`; boolean, required) — Defines whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/firewall/lockdowns/methods/delete/index.md
