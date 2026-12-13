---
title: "Delete list items"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete list items

Path: API Reference › Rules › Lists › Items

`DELETE /accounts/{account_id}/rules/lists/{list_id}/items`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/rules/lists/{list_id}/items`

Removes one or more items from a list.

This operation is asynchronous. To get the current operation status, invoke the `Get bulk operation status` endpoint with the returned `operation_id`.

There is a limit of 1 pending bulk operation per account. If an outstanding bulk operation is in progress, the request will be rejected.

Accepted token permissions (at least one required): `Account Filter Lists Edit`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `list_id` (`lists-delete-list-items.path.list_id`; string, required) — The unique ID of the list.
  - maxLength: `32` · minLength: `32` · example: `"2c0fc9fa937b11eaa1b71c4d701ab86e"`
- `account_id` (`lists-delete-list-items.path.account_id`; string, required) — The Account ID for this resource.
  - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `items` (`lists-delete-list-items.items`; array of object, optional) — The list items to delete, identified by their unique IDs.
  - `id` (`lists-delete-list-items.items.id`; string, required) — Defines the unique ID of the item in the List.
    - maxLength: `32` · minLength: `32` · example: `"34b12448945f11eaa1b71c4d701ab86e"`

## Example request

```json
{
  "items": [
    {
      "id": "34b12448945f11eaa1b71c4d701ab86e"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf rules lists items delete <list-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/rules/lists/$LIST_ID/items \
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

const item = await client.rules.lists.items.delete('2c0fc9fa937b11eaa1b71c4d701ab86e', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(item.operation_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
item = client.rules.lists.items.delete(
    list_id="2c0fc9fa937b11eaa1b71c4d701ab86e",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(item.operation_id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/rules"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  item, err := client.Rules.Lists.Items.Delete(
    context.TODO(),
    "2c0fc9fa937b11eaa1b71c4d701ab86e",
    rules.ListItemDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", item.OperationID)
}

```

### Terraform

```terraform
resource "cloudflare_list_item" "example_list_item" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  list_id = "2c0fc9fa937b11eaa1b71c4d701ab86e"
  ip = "10.0.0.1"
}

# Import an existing cloudflare_list_item:
# terraform import cloudflare_list_item.example '<account_id>/<list_id>/<item_id>'
```

## Responses

### 200

Delete list items response.

#### Example

```json
{
  "result": {
    "operation_id": "4da8780eeb215e6cb7f48dd981c4ea02"
  },
  "errors": [],
  "messages": [],
  "success": true
}
```

- `result` (`lists-delete-list-items.response.200.result`; any of, required)
  - any of the following: `object`, `array<object>`
- `errors` (`lists-delete-list-items.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`lists-delete-list-items.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`lists-delete-list-items.response.200.errors.message`; string, required)
- `messages` (`lists-delete-list-items.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`lists-delete-list-items.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`lists-delete-list-items.response.200.messages.message`; string, required)
- `success` (`lists-delete-list-items.response.200.success`; boolean, required) — Defines whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Delete list items response failure.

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

- `errors` (`lists-delete-list-items.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`lists-delete-list-items.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`lists-delete-list-items.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`lists-delete-list-items.response.4XX.success`; boolean, required) — Defines whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/rules/lists/items/methods/delete/index.md
