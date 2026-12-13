---
title: "List Managed Transforms"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Managed Transforms

Path: API Reference › Managed Transforms

`GET /zones/{zone_id}/managed_headers`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/managed_headers`

Lists the available Managed Transforms for a zone, including their enabled state, grouped by request and response headers.

Accepted token permissions (at least one required): `Account Custom Error Rules Write`, `Account Custom Error Rules Read`, `Response Compression Write`, `Response Compression Read`, `Account Custom Pages Write`, `Account Custom Pages Read`, `Custom Pages Write`, `Custom Pages Read`, `Config Settings Write`, `Config Settings Read`, `Dynamic URL Redirects Write`, `Dynamic URL Redirects Read`, `Cache Settings Write`, `Cache Settings Read`, `Custom Errors Write`, `Custom Errors Read`, `Origin Write`, `Origin Read`, `Managed headers Write`, `Managed headers Read`, `Zone Transform Rules Write`, `Zone Transform Rules Read`, `Mass URL Redirects Write`, `Mass URL Redirects Read`, `Magic Firewall Write`, `Magic Firewall Read`, `L4 DDoS Managed Ruleset Write`, `L4 DDoS Managed Ruleset Read`, `HTTP DDoS Managed Ruleset Write`, `HTTP DDoS Managed Ruleset Read`, `Sanitize Write`, `Sanitize Read`, `Transform Rules Write`, `Transform Rules Read`, `Select Configuration Write`, `Select Configuration Read`, `Bot Management Write`, `Bot Management Read`, `Zone WAF Write`, `Zone WAF Read`, `Account WAF Write`, `Account WAF Read`, `Account Rulesets Read`, `Account Rulesets Write`, `Logs Write`, `Logs Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`listManagedTransforms.path.zone_id`; string, required) — The unique ID of the zone.
  - pattern: `^[0-9a-f]{32}$` · example: `"9f1839b6152d298aca64c4e906b6d074"`

## Code samples

### cf CLI

```cf
cf managed-transforms list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/managed_headers \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const managedTransforms = await client.managedTransforms.list({
  zone_id: '9f1839b6152d298aca64c4e906b6d074',
});

console.log(managedTransforms);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
managed_transforms = client.managed_transforms.list(
    zone_id="9f1839b6152d298aca64c4e906b6d074",
)
print(managed_transforms)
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
  managedTransforms, err := client.ManagedTransforms.List(context.TODO(), managed_transforms.ManagedTransformListParams{
    ZoneID: cloudflare.F("9f1839b6152d298aca64c4e906b6d074"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", managedTransforms)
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

data "cloudflare_managed_transforms" "example_managed_transforms" {
  zone_id = "9f1839b6152d298aca64c4e906b6d074"
}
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

- `errors` (`listManagedTransforms.response.200.errors`; array of object, required)
  - one of `[]`
  - `message` (`listManagedTransforms.response.200.errors.message`; string, required) — A text description of this message.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`listManagedTransforms.response.200.errors.code`; integer, optional) — A unique code for this message.
    - example: `10000`
  - `source` (`listManagedTransforms.response.200.errors.source`; object, optional) — The source of this message.
    - `pointer` (`listManagedTransforms.response.200.errors.source.pointer`; string, required) — A JSON pointer to the field that is the source of the message.
      - minLength: `1` · example: `"/rules/0/action"`
- `messages` (`listManagedTransforms.response.200.messages`; array of object, required) — A list of warning messages.
  - `message` (`listManagedTransforms.response.200.messages.message`; string, required) — A text description of this message.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`listManagedTransforms.response.200.messages.code`; integer, optional) — A unique code for this message.
    - example: `10000`
  - `source` (`listManagedTransforms.response.200.messages.source`; object, optional) — The source of this message.
    - `pointer` (`listManagedTransforms.response.200.messages.source.pointer`; string, required) — A JSON pointer to the field that is the source of the message.
      - minLength: `1` · example: `"/rules/0/action"`
- `result` (`listManagedTransforms.response.200.result`; object, required) — A Managed Transforms object.
  - `managed_request_headers` (`listManagedTransforms.response.200.result.managed_request_headers`; array of unknown, required) — The list of Managed Request Transforms.
    - `enabled` (`listManagedTransforms.response.200.result.managed_request_headers.enabled`; boolean, required) — Whether the Managed Transform is enabled.
      - example: `true`
    - `has_conflict` (`listManagedTransforms.response.200.result.managed_request_headers.has_conflict`; boolean, required) — Whether the Managed Transform conflicts with the currently-enabled Managed Transforms.
      - example: `false`
    - `id` (`listManagedTransforms.response.200.result.managed_request_headers.id`; string, required)
      - example: `"add_bot_protection_headers"`
    - `conflicts_with` (`listManagedTransforms.response.200.result.managed_request_headers.conflicts_with`; array of unknown, optional) — The Managed Transforms that this Managed Transform conflicts with.
      - minLength: `1`
  - `managed_response_headers` (`listManagedTransforms.response.200.result.managed_response_headers`; array of unknown, required) — The list of Managed Response Transforms.
    - `enabled` (`listManagedTransforms.response.200.result.managed_response_headers.enabled`; boolean, required) — Whether the Managed Transform is enabled.
      - example: `true`
    - `has_conflict` (`listManagedTransforms.response.200.result.managed_response_headers.has_conflict`; boolean, required) — Whether the Managed Transform conflicts with the currently-enabled Managed Transforms.
      - example: `false`
    - `id` (`listManagedTransforms.response.200.result.managed_response_headers.id`; string, required)
      - example: `"add_security_headers"`
    - `conflicts_with` (`listManagedTransforms.response.200.result.managed_response_headers.conflicts_with`; array of unknown, optional) — The Managed Transforms that this Managed Transform conflicts with.
      - minLength: `1`
- `success` (`listManagedTransforms.response.200.success`; boolean, required)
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

- `errors` (`listManagedTransforms.response.4XX.errors`; array of object, required) — A list of error messages.
  - `message` (`listManagedTransforms.response.4XX.errors.message`; string, required) — A text description of this message.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`listManagedTransforms.response.4XX.errors.code`; integer, optional) — A unique code for this message.
    - example: `10000`
  - `source` (`listManagedTransforms.response.4XX.errors.source`; object, optional) — The source of this message.
    - `pointer` (`listManagedTransforms.response.4XX.errors.source.pointer`; string, required) — A JSON pointer to the field that is the source of the message.
      - minLength: `1` · example: `"/rules/0/action"`
- `messages` (`listManagedTransforms.response.4XX.messages`; array of object, required) — A list of warning messages.
  - `message` (`listManagedTransforms.response.4XX.messages.message`; string, required) — A text description of this message.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`listManagedTransforms.response.4XX.messages.code`; integer, optional) — A unique code for this message.
    - example: `10000`
  - `source` (`listManagedTransforms.response.4XX.messages.source`; object, optional) — The source of this message.
    - `pointer` (`listManagedTransforms.response.4XX.messages.source.pointer`; string, required) — A JSON pointer to the field that is the source of the message.
      - minLength: `1` · example: `"/rules/0/action"`
- `result` (`listManagedTransforms.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`listManagedTransforms.response.4XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/managed-transforms/methods/list/index.md
