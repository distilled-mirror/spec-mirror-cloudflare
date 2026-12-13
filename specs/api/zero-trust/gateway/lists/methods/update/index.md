---
title: "Update Zero Trust list"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Zero Trust list

Path: API Reference › Zero Trust › Gateway › Lists

`PUT /accounts/{account_id}/gateway/lists/{list_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/gateway/lists/{list_id}`

Updates a configured Zero Trust list. Skips updating list items if not included in the payload. A non empty list items will overwrite the existing list.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `list_id` (`zero-trust-lists-update-zero-trust-list.path.list_id`; string, required) — Identify the API resource with a UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `account_id` (`zero-trust-lists-update-zero-trust-list.path.account_id`; string, required) — Specify the Cloudflare account identifier.
  - example: `"699d98642c564d2e855e9661899b7252"`

## Request body

_Required._

- `name` (`zero-trust-lists-update-zero-trust-list.name`; string, required) — Specify the list name.
  - example: `"Admin Serial Numbers"`
- `description` (`zero-trust-lists-update-zero-trust-list.description`; string, optional) — Provide the list description.
  - example: `"The serial numbers for administrators"`
- `items` (`zero-trust-lists-update-zero-trust-list.items`; array of object, optional) — Add items to the list.
  - `description` (`zero-trust-lists-update-zero-trust-list.items.description`; string, optional) — Provide the list item description (optional).
    - minimum: `0` · example: `"Austin office IP"`
  - `value` (`zero-trust-lists-update-zero-trust-list.items.value`; string, optional) — Specify the item value.
    - example: `"8GE8721REF"`

## Example request

```json
{
  "description": "The serial numbers for administrators",
  "items": [
    {
      "description": "Austin office IP",
      "value": "8GE8721REF"
    }
  ],
  "name": "Admin Serial Numbers"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust gateway lists update <list-id> \
    --name <name>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/lists/$LIST_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"Admin Serial Numbers"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const gatewayList = await client.zeroTrust.gateway.lists.update(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: '699d98642c564d2e855e9661899b7252', name: 'Admin Serial Numbers' },
);

console.log(gatewayList.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
gateway_list = client.zero_trust.gateway.lists.update(
    list_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="699d98642c564d2e855e9661899b7252",
    name="Admin Serial Numbers",
)
print(gateway_list.id)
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
  gatewayList, err := client.ZeroTrust.Gateway.Lists.Update(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.GatewayListUpdateParams{
      AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
      Name: cloudflare.F("Admin Serial Numbers"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", gatewayList.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_list" "example_zero_trust_list" {
  account_id = "699d98642c564d2e855e9661899b7252"
  name = "Admin Serial Numbers"
  type = "SERIAL"
  description = "The serial numbers for administrators"
  items = [{
    description = "Austin office IP"
    value = "8GE8721REF"
  }]
}

# Import an existing cloudflare_zero_trust_list:
# terraform import cloudflare_zero_trust_list.example '<account_id>/<list_id>'
```

## Responses

### 200

Update Zero Trust list response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "count": 20,
    "created_at": "2014-01-01T05:20:00.12345Z",
    "description": "The serial numbers for administrators",
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "items": [
      {
        "created_at": "2014-01-01T05:20:00.12345Z",
        "description": "Austin office IP",
        "value": "8GE8721REF"
      }
    ],
    "name": "Admin Serial Numbers",
    "type": "SERIAL",
    "updated_at": "2014-01-01T05:20:00.12345Z"
  }
}
```

- `errors` (`zero-trust-lists-update-zero-trust-list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-lists-update-zero-trust-list.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-lists-update-zero-trust-list.response.200.errors.message`; string, required)
- `messages` (`zero-trust-lists-update-zero-trust-list.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-lists-update-zero-trust-list.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-lists-update-zero-trust-list.response.200.messages.message`; string, required)
- `success` (`zero-trust-lists-update-zero-trust-list.response.200.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zero-trust-lists-update-zero-trust-list.response.200.result`; object, optional)
  - `count` (`zero-trust-lists-update-zero-trust-list.response.200.result.count`; number, optional) — Indicate the number of items in the list.
    - example: `20`
  - `created_at` (`zero-trust-lists-update-zero-trust-list.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `description` (`zero-trust-lists-update-zero-trust-list.response.200.result.description`; string, optional) — Provide the list description.
    - example: `"The serial numbers for administrators"`
  - `id` (`zero-trust-lists-update-zero-trust-list.response.200.result.id`; string, optional) — Identify the API resource with a UUID.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `items` (`zero-trust-lists-update-zero-trust-list.response.200.result.items`; array of object, optional) — Provide the list items.
    - `created_at` (`zero-trust-lists-update-zero-trust-list.response.200.result.items.created_at`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `description` (`zero-trust-lists-update-zero-trust-list.response.200.result.items.description`; string, optional) — Provide the list item description (optional).
      - minimum: `0` · example: `"Austin office IP"`
    - `value` (`zero-trust-lists-update-zero-trust-list.response.200.result.items.value`; string, optional) — Specify the item value.
      - example: `"8GE8721REF"`
  - `name` (`zero-trust-lists-update-zero-trust-list.response.200.result.name`; string, optional) — Specify the list name.
    - example: `"Admin Serial Numbers"`
  - `type` (`zero-trust-lists-update-zero-trust-list.response.200.result.type`; string, optional) — Specify the list type.
    - one of `"SERIAL"`, `"URL"`, `"DOMAIN"`, `"EMAIL"`, `"IP"`, `"CATEGORY"`, `"LOCATION"`, `"DEVICE"`, `"AAGUID"` · example: `"SERIAL"`
  - `updated_at` (`zero-trust-lists-update-zero-trust-list.response.200.result.updated_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

### 4XX

Update Zero Trust list response failure.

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

- `errors` (`zero-trust-lists-update-zero-trust-list.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-lists-update-zero-trust-list.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-lists-update-zero-trust-list.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-lists-update-zero-trust-list.response.4XX.messages.message`; string, required)
- `result` (`zero-trust-lists-update-zero-trust-list.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-lists-update-zero-trust-list.response.4XX.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/gateway/lists/methods/update/index.md
