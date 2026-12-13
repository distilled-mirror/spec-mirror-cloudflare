---
title: "Update Managed Transforms"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Managed Transforms

Path: API Reference › Managed Transforms

`PATCH /zones/{zone_id}/managed_headers`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/managed_headers`

Updates the enabled state of one or more Managed Transforms for a zone. Returns the available Managed Transforms and their updated state, grouped by request and response headers.

Accepted token permissions (at least one required): `Account Custom Error Rules Write`, `Response Compression Write`, `Account Custom Pages Write`, `Custom Pages Write`, `Config Settings Write`, `Dynamic URL Redirects Write`, `Cache Settings Write`, `Custom Errors Write`, `Origin Write`, `Managed headers Write`, `Zone Transform Rules Write`, `Mass URL Redirects Write`, `Magic Firewall Write`, `L4 DDoS Managed Ruleset Write`, `HTTP DDoS Managed Ruleset Write`, `Sanitize Write`, `Transform Rules Write`, `Select Configuration Write`, `Bot Management Write`, `Zone WAF Write`, `Account WAF Write`, `Account Rulesets Write`, `Logs Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`updateManagedTransforms.path.zone_id`; string, required) — The unique ID of the zone.
  - pattern: `^[0-9a-f]{32}$` · example: `"9f1839b6152d298aca64c4e906b6d074"`

## Request body

_Required._

- `managed_request_headers` (`updateManagedTransforms.managed_request_headers`; array of unknown, optional) — The list of Managed Request Transforms.
  - `enabled` (`updateManagedTransforms.managed_request_headers.enabled`; boolean, required) — Whether the Managed Transform is enabled.
    - example: `true`
  - `id` (`updateManagedTransforms.managed_request_headers.id`; string, required)
    - example: `"add_bot_protection_headers"`
- `managed_response_headers` (`updateManagedTransforms.managed_response_headers`; array of unknown, optional) — The list of Managed Response Transforms.
  - `enabled` (`updateManagedTransforms.managed_response_headers.enabled`; boolean, required) — Whether the Managed Transform is enabled.
    - example: `true`
  - `id` (`updateManagedTransforms.managed_response_headers.id`; string, required)
    - example: `"add_security_headers"`

## Example request

```json
{
  "managed_request_headers": [
    {
      "enabled": true,
      "id": "add_bot_protection_headers"
    }
  ],
  "managed_response_headers": [
    {
      "enabled": true,
      "id": "add_security_headers"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf managed-transforms update
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/managed_headers \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.managedTransforms.edit({
  zone_id: '9f1839b6152d298aca64c4e906b6d074',
});

console.log(response);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.managed_transforms.edit(
    zone_id="9f1839b6152d298aca64c4e906b6d074",
)
print(response)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/managed_transforms"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.ManagedTransforms.Edit(context.TODO(), managed_transforms.ManagedTransformEditParams{
    ZoneID: cloudflare.F("9f1839b6152d298aca64c4e906b6d074"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response)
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

### 200

A Managed Transforms response.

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
  "result": {
    "managed_request_headers": [
      {
        "conflicts_with": [
          "add_true_client_ip_headers"
        ],
        "enabled": true,
        "has_conflict": false,
        "id": "add_bot_protection_headers"
      }
    ],
    "managed_response_headers": [
      {
        "conflicts_with": [
          "add_true_client_ip_headers"
        ],
        "enabled": true,
        "has_conflict": false,
        "id": "add_security_headers"
      }
    ]
  },
  "success": true
}
```

- `errors` (`updateManagedTransforms.response.200.errors`; array of object, required)
  - one of `[]`
  - `message` (`updateManagedTransforms.response.200.errors.message`; string, required) — A text description of this message.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`updateManagedTransforms.response.200.errors.code`; integer, optional) — A unique code for this message.
    - example: `10000`
  - `source` (`updateManagedTransforms.response.200.errors.source`; object, optional) — The source of this message.
    - `pointer` (`updateManagedTransforms.response.200.errors.source.pointer`; string, required) — A JSON pointer to the field that is the source of the message.
      - minLength: `1` · example: `"/rules/0/action"`
- `messages` (`updateManagedTransforms.response.200.messages`; array of object, required) — A list of warning messages.
  - `message` (`updateManagedTransforms.response.200.messages.message`; string, required) — A text description of this message.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`updateManagedTransforms.response.200.messages.code`; integer, optional) — A unique code for this message.
    - example: `10000`
  - `source` (`updateManagedTransforms.response.200.messages.source`; object, optional) — The source of this message.
    - `pointer` (`updateManagedTransforms.response.200.messages.source.pointer`; string, required) — A JSON pointer to the field that is the source of the message.
      - minLength: `1` · example: `"/rules/0/action"`
- `result` (`updateManagedTransforms.response.200.result`; object, required) — A Managed Transforms object.
  - `managed_request_headers` (`updateManagedTransforms.response.200.result.managed_request_headers`; array of unknown, required) — The list of Managed Request Transforms.
    - `enabled` (`updateManagedTransforms.response.200.result.managed_request_headers.enabled`; boolean, required) — Whether the Managed Transform is enabled.
      - example: `true`
    - `has_conflict` (`updateManagedTransforms.response.200.result.managed_request_headers.has_conflict`; boolean, required) — Whether the Managed Transform conflicts with the currently-enabled Managed Transforms.
      - example: `false`
    - `id` (`updateManagedTransforms.response.200.result.managed_request_headers.id`; string, required)
      - example: `"add_bot_protection_headers"`
    - `conflicts_with` (`updateManagedTransforms.response.200.result.managed_request_headers.conflicts_with`; array of unknown, optional) — The Managed Transforms that this Managed Transform conflicts with.
      - minLength: `1`
  - `managed_response_headers` (`updateManagedTransforms.response.200.result.managed_response_headers`; array of unknown, required) — The list of Managed Response Transforms.
    - `enabled` (`updateManagedTransforms.response.200.result.managed_response_headers.enabled`; boolean, required) — Whether the Managed Transform is enabled.
      - example: `true`
    - `has_conflict` (`updateManagedTransforms.response.200.result.managed_response_headers.has_conflict`; boolean, required) — Whether the Managed Transform conflicts with the currently-enabled Managed Transforms.
      - example: `false`
    - `id` (`updateManagedTransforms.response.200.result.managed_response_headers.id`; string, required)
      - example: `"add_security_headers"`
    - `conflicts_with` (`updateManagedTransforms.response.200.result.managed_response_headers.conflicts_with`; array of unknown, optional) — The Managed Transforms that this Managed Transform conflicts with.
      - minLength: `1`
- `success` (`updateManagedTransforms.response.200.success`; boolean, required)
  - one of `true`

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

- `errors` (`updateManagedTransforms.response.4XX.errors`; array of object, required) — A list of error messages.
  - `message` (`updateManagedTransforms.response.4XX.errors.message`; string, required) — A text description of this message.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`updateManagedTransforms.response.4XX.errors.code`; integer, optional) — A unique code for this message.
    - example: `10000`
  - `source` (`updateManagedTransforms.response.4XX.errors.source`; object, optional) — The source of this message.
    - `pointer` (`updateManagedTransforms.response.4XX.errors.source.pointer`; string, required) — A JSON pointer to the field that is the source of the message.
      - minLength: `1` · example: `"/rules/0/action"`
- `messages` (`updateManagedTransforms.response.4XX.messages`; array of object, required) — A list of warning messages.
  - `message` (`updateManagedTransforms.response.4XX.messages.message`; string, required) — A text description of this message.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`updateManagedTransforms.response.4XX.messages.code`; integer, optional) — A unique code for this message.
    - example: `10000`
  - `source` (`updateManagedTransforms.response.4XX.messages.source`; object, optional) — The source of this message.
    - `pointer` (`updateManagedTransforms.response.4XX.messages.source.pointer`; string, required) — A JSON pointer to the field that is the source of the message.
      - minLength: `1` · example: `"/rules/0/action"`
- `result` (`updateManagedTransforms.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`updateManagedTransforms.response.4XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/managed-transforms/methods/update/index.md
