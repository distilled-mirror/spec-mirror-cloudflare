---
title: "Delete Zero Trust list"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Zero Trust list

Path: API Reference › Zero Trust › Gateway › Lists

`DELETE /accounts/{account_id}/gateway/lists/{list_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/gateway/lists/{list_id}`

Deletes a Zero Trust list.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `list_id` (`zero-trust-lists-delete-zero-trust-list.path.list_id`; string, required) — Identify the API resource with a UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `account_id` (`zero-trust-lists-delete-zero-trust-list.path.account_id`; string, required) — Specify the Cloudflare account identifier.
  - example: `"699d98642c564d2e855e9661899b7252"`

## Code samples

### cf CLI

```cf
cf zero-trust gateway lists delete <list-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/lists/$LIST_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const list = await client.zeroTrust.gateway.lists.delete('f174e90a-fafe-4643-bbbc-4a0ed4fc8415', {
  account_id: '699d98642c564d2e855e9661899b7252',
});

console.log(list);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
list = client.zero_trust.gateway.lists.delete(
    list_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="699d98642c564d2e855e9661899b7252",
)
print(list)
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
  list, err := client.ZeroTrust.Gateway.Lists.Delete(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.GatewayListDeleteParams{
      AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", list)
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

Delete Zero Trust list response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {}
}
```

- `errors` (`zero-trust-lists-delete-zero-trust-list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-lists-delete-zero-trust-list.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-lists-delete-zero-trust-list.response.200.errors.message`; string, required)
- `messages` (`zero-trust-lists-delete-zero-trust-list.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-lists-delete-zero-trust-list.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-lists-delete-zero-trust-list.response.200.messages.message`; string, required)
- `success` (`zero-trust-lists-delete-zero-trust-list.response.200.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zero-trust-lists-delete-zero-trust-list.response.200.result`; object, optional)

### 4XX

Delete Zero Trust list response failure.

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

- `errors` (`zero-trust-lists-delete-zero-trust-list.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-lists-delete-zero-trust-list.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-lists-delete-zero-trust-list.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-lists-delete-zero-trust-list.response.4XX.messages.message`; string, required)
- `result` (`zero-trust-lists-delete-zero-trust-list.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-lists-delete-zero-trust-list.response.4XX.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/gateway/lists/methods/delete/index.md
