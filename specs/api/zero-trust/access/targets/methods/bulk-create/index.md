---
title: "Create new targets"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create new targets

Path: API Reference › Zero Trust › Access › Targets

`PUT /accounts/{account_id}/infrastructure/targets/batch`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/infrastructure/targets/batch`

Adds one or more targets.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`infra-targets-put-batch.path.account_id`; string, required) — Account identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `hostname` (`infra-targets-put-batch.hostname`; string, required) — For an IP target, a non-unique label for the target. Case insensitive, maximum length of 255 characters, supports the use of special characters dash and period, does not support spaces, and must start and end with an alphanumeric character. For a hostname target, the fully qualified domain name that identifies the target, unique in the account. It must be in canonical form: lowercase, without a trailing dot, with internationalized names in Punycode, and without wildcards. A name that is not canonical is rejected, and the error includes its canonical form.
  - example: `"infra-access-target"`
- `ip` (`infra-targets-put-batch.ip`; object, optional) — The IPv4/IPv6 address that identifies where to reach a target
  - `ipv4` (`infra-targets-put-batch.ip.ipv4`; object, optional) — The target's IPv4 address
    - `ip_addr` (`infra-targets-put-batch.ip.ipv4.ip_addr`; string, optional) — IP address of the target
      - example: `"187.26.29.249"`
    - `virtual_network_id` (`infra-targets-put-batch.ip.ipv4.virtual_network_id`; string, optional) — (optional) Private virtual network identifier for the target. If omitted, the default virtual network ID will be used.
      - format: `uuid` · example: `"c77b744e-acc8-428f-9257-6878c046ed55"`
  - `ipv6` (`infra-targets-put-batch.ip.ipv6`; object, optional) — The target's IPv6 address
    - `ip_addr` (`infra-targets-put-batch.ip.ipv6.ip_addr`; string, optional) — IP address of the target
      - example: `"64c0:64e8:f0b4:8dbf:7104:72b0:ec8f:f5e0"`
    - `virtual_network_id` (`infra-targets-put-batch.ip.ipv6.virtual_network_id`; string, optional) — (optional) Private virtual network identifier for the target. If omitted, the default virtual network ID will be used.
      - format: `uuid` · example: `"c77b744e-acc8-428f-9257-6878c046ed55"`
- `tags` (`infra-targets-put-batch.tags`; map of string, optional, nullable) — Optional tags to associate with the target. Keys and values are user-defined strings.
- `target_type` (`infra-targets-put-batch.target_type`; string, optional) — The type of target. `ip` (the default) targets a server by its IP addresses and requires `ip`. `hostname` targets a server by its fully qualified domain name, which a Cloudflare Tunnel hostname route makes reachable, and must not include `ip`. The type of an existing target cannot be changed.
  - one of `"ip"`, `"hostname"` · example: `"ip"`

## Example request

```json
[
  {
    "hostname": "infra-access-target",
    "ip": {
      "ipv4": {
        "ip_addr": "187.26.29.249",
        "virtual_network_id": "c77b744e-acc8-428f-9257-6878c046ed55"
      },
      "ipv6": {
        "ip_addr": "64c0:64e8:f0b4:8dbf:7104:72b0:ec8f:f5e0",
        "virtual_network_id": "c77b744e-acc8-428f-9257-6878c046ed55"
      }
    },
    "tags": {
      "property1": "string",
      "property2": "string"
    },
    "target_type": "ip"
  }
]
```

## Code samples

### cf CLI

```cf
cf zero-trust access targets bulk-create
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/infrastructure/targets/batch \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '[{"hostname":"infra-access-target"}]'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const targetBulkUpdateResponse of client.zeroTrust.access.infrastructure.targets.bulkUpdate(
  {
    account_id: '023e105f4ecef8ad9ca31a8372d0c353',
    body: [
      {
        hostname: 'infra-access-target',
        ip: {},
      },
    ],
  },
)) {
  console.log(targetBulkUpdateResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.access.infrastructure.targets.bulk_update(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    body=[{
        "hostname": "infra-access-target",
        "ip": {},
    }],
)
page = page.result[0]
print(page.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.ZeroTrust.Access.Infrastructure.Targets.BulkUpdate(context.TODO(), zero_trust.AccessInfrastructureTargetBulkUpdateParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Body: []zero_trust.AccessInfrastructureTargetBulkUpdateParamsBody{zero_trust.AccessInfrastructureTargetBulkUpdateParamsBody{
      Hostname: cloudflare.F("infra-access-target"),
      IP: cloudflare.F(zero_trust.AccessInfrastructureTargetBulkUpdateParamsBodyIP{

      }),
    }},
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Successfully created the targets.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "created_at": "2019-08-24T14:15:22Z",
      "hostname": "infra-access-target",
      "id": "0191dce4-9ab4-7fce-b660-8e5dec5172da",
      "ip": {
        "ipv4": {
          "ip_addr": "187.26.29.249",
          "virtual_network_id": "c77b744e-acc8-428f-9257-6878c046ed55"
        },
        "ipv6": {
          "ip_addr": "64c0:64e8:f0b4:8dbf:7104:72b0:ec8f:f5e0",
          "virtual_network_id": "c77b744e-acc8-428f-9257-6878c046ed55"
        }
      },
      "modified_at": "2019-08-24T14:15:22Z",
      "tags": {
        "property1": "string",
        "property2": "string"
      },
      "target_type": "ip"
    }
  ]
}
```

- `errors` (`infra-targets-put-batch.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`infra-targets-put-batch.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`infra-targets-put-batch.response.200.errors.message`; string, required)
  - `documentation_url` (`infra-targets-put-batch.response.200.errors.documentation_url`; string, optional)
  - `source` (`infra-targets-put-batch.response.200.errors.source`; object, optional)
    - `pointer` (`infra-targets-put-batch.response.200.errors.source.pointer`; string, optional)
- `messages` (`infra-targets-put-batch.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`infra-targets-put-batch.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`infra-targets-put-batch.response.200.messages.message`; string, required)
  - `documentation_url` (`infra-targets-put-batch.response.200.messages.documentation_url`; string, optional)
  - `source` (`infra-targets-put-batch.response.200.messages.source`; object, optional)
    - `pointer` (`infra-targets-put-batch.response.200.messages.source.pointer`; string, optional)
- `success` (`infra-targets-put-batch.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`infra-targets-put-batch.response.200.result`; array of object, optional)
  - `created_at` (`infra-targets-put-batch.response.200.result.created_at`; string, required) — Date and time at which the target was created
    - format: `date-time` · example: `"2019-08-24T14:15:22Z"`
  - `hostname` (`infra-targets-put-batch.response.200.result.hostname`; string, required) — For an IP target, a non-unique label for the target. For a hostname target, the canonical fully qualified domain name that identifies the target.
    - example: `"infra-access-target"`
  - `id` (`infra-targets-put-batch.response.200.result.id`; string, required) — Target identifier
    - format: `uuid` · maxLength: `36` · example: `"0191dce4-9ab4-7fce-b660-8e5dec5172da"`
  - `modified_at` (`infra-targets-put-batch.response.200.result.modified_at`; string, required) — Date and time at which the target was modified
    - format: `date-time` · example: `"2019-08-24T14:15:22Z"`
  - `target_type` (`infra-targets-put-batch.response.200.result.target_type`; string, required) — The type of target: `ip` or `hostname`. Only IP targets have `ip`.
    - one of `"ip"`, `"hostname"` · example: `"ip"`
  - `ip` (`infra-targets-put-batch.response.200.result.ip`; object, optional) — The IPv4/IPv6 address that identifies where to reach a target
    - `ipv4` (`infra-targets-put-batch.response.200.result.ip.ipv4`; object, optional) — The target's IPv4 address
      - `ip_addr` (`infra-targets-put-batch.response.200.result.ip.ipv4.ip_addr`; string, optional) — IP address of the target
        - example: `"187.26.29.249"`
      - `virtual_network_id` (`infra-targets-put-batch.response.200.result.ip.ipv4.virtual_network_id`; string, optional) — (optional) Private virtual network identifier for the target. If omitted, the default virtual network ID will be used.
        - format: `uuid` · example: `"c77b744e-acc8-428f-9257-6878c046ed55"`
    - `ipv6` (`infra-targets-put-batch.response.200.result.ip.ipv6`; object, optional) — The target's IPv6 address
      - `ip_addr` (`infra-targets-put-batch.response.200.result.ip.ipv6.ip_addr`; string, optional) — IP address of the target
        - example: `"64c0:64e8:f0b4:8dbf:7104:72b0:ec8f:f5e0"`
      - `virtual_network_id` (`infra-targets-put-batch.response.200.result.ip.ipv6.virtual_network_id`; string, optional) — (optional) Private virtual network identifier for the target. If omitted, the default virtual network ID will be used.
        - format: `uuid` · example: `"c77b744e-acc8-428f-9257-6878c046ed55"`
  - `tags` (`infra-targets-put-batch.response.200.result.tags`; map of string, optional, nullable) — Tags assigned to the target. Empty when no tags are assigned.

### 4XX

Failed to create the targets.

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

- `errors` (`infra-targets-put-batch.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`infra-targets-put-batch.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`infra-targets-put-batch.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`infra-targets-put-batch.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/targets/methods/bulk-create/index.md
