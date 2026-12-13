---
title: "Delete Managed Transforms"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Managed Transforms

Path: API Reference › Managed Transforms

`DELETE /zones/{zone_id}/managed_headers`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/managed_headers`

Disables all Managed Transforms for a zone.

Accepted token permissions (at least one required): `Account Custom Error Rules Write`, `Response Compression Write`, `Account Custom Pages Write`, `Custom Pages Write`, `Config Settings Write`, `Dynamic URL Redirects Write`, `Cache Settings Write`, `Custom Errors Write`, `Origin Write`, `Managed headers Write`, `Zone Transform Rules Write`, `Mass URL Redirects Write`, `Magic Firewall Write`, `L4 DDoS Managed Ruleset Write`, `HTTP DDoS Managed Ruleset Write`, `Sanitize Write`, `Transform Rules Write`, `Select Configuration Write`, `Bot Management Write`, `Zone WAF Write`, `Account WAF Write`, `Account Rulesets Write`, `Logs Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`deleteManagedTransforms.path.zone_id`; string, required) — The unique ID of the zone.
  - pattern: `^[0-9a-f]{32}$` · example: `"9f1839b6152d298aca64c4e906b6d074"`

## Code samples

### cf CLI

```cf
cf managed-transforms delete
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/zones/$ZONE_ID/managed_headers \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

await client.managedTransforms.delete({ zone_id: '9f1839b6152d298aca64c4e906b6d074' });
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
client.managed_transforms.delete(
    zone_id="9f1839b6152d298aca64c4e906b6d074",
)
```

### Go

```go
package main

import (
  "context"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/managed_transforms"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  err := client.ManagedTransforms.Delete(context.TODO(), managed_transforms.ManagedTransformDeleteParams{
    ZoneID: cloudflare.F("9f1839b6152d298aca64c4e906b6d074"),
  })
  if err != nil {
    panic(err.Error())
  }
}

```

### Terraform

```terraform
resource "cloudflare_managed_transforms" "example_managed_transforms" {
  zone_id = "9f1839b6152d298aca64c4e906b6d074"
  managed_request_headers = [{
    id = "add_bot_protection_headers"
    enabled = true
  }]
  managed_response_headers = [{
    id = "add_security_headers"
    enabled = true
  }]
}

# Import an existing cloudflare_managed_transforms:
# terraform import cloudflare_managed_transforms.example '<zone_id>'
```

## Responses

### 204

An empty response.

### 4XX

A failure response.

#### Example

```json
{
  "errors": [
    {
      "code": 10000,
      "message": "something bad happened",
      "source": {
        "pointer": "/rules/0/action"
      }
    }
  ],
  "messages": [
    {
      "code": 10000,
      "message": "something bad happened",
      "source": {
        "pointer": "/rules/0/action"
      }
    }
  ],
  "result": null,
  "success": false
}
```

- `errors` (`deleteManagedTransforms.response.4XX.errors`; array of object, required) — A list of error messages.
  - `message` (`deleteManagedTransforms.response.4XX.errors.message`; string, required) — A text description of this message.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`deleteManagedTransforms.response.4XX.errors.code`; integer, optional) — A unique code for this message.
    - example: `10000`
  - `source` (`deleteManagedTransforms.response.4XX.errors.source`; object, optional) — The source of this message.
    - `pointer` (`deleteManagedTransforms.response.4XX.errors.source.pointer`; string, required) — A JSON pointer to the field that is the source of the message.
      - minLength: `1` · example: `"/rules/0/action"`
- `messages` (`deleteManagedTransforms.response.4XX.messages`; array of object, required) — A list of warning messages.
  - `message` (`deleteManagedTransforms.response.4XX.messages.message`; string, required) — A text description of this message.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`deleteManagedTransforms.response.4XX.messages.code`; integer, optional) — A unique code for this message.
    - example: `10000`
  - `source` (`deleteManagedTransforms.response.4XX.messages.source`; object, optional) — The source of this message.
    - `pointer` (`deleteManagedTransforms.response.4XX.messages.source.pointer`; string, required) — A JSON pointer to the field that is the source of the message.
      - minLength: `1` · example: `"/rules/0/action"`
- `result` (`deleteManagedTransforms.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`deleteManagedTransforms.response.4XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/managed-transforms/methods/delete/index.md
