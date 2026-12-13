---
title: "Get a list item"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a list item

Path: API Reference › Rules › Lists › Items

`GET /accounts/{account_id}/rules/lists/{list_id}/items/{item_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/rules/lists/{list_id}/items/{item_id}`

Fetches a list item in the list.

Accepted token permissions (at least one required): `Account Filter Lists Edit`, `Account Filter Lists Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `item_id` (`lists-get-a-list-item.path.item_id`; string, required) — Defines the unique ID of the item in the List.
  - maxLength: `32` · minLength: `32` · example: `"34b12448945f11eaa1b71c4d701ab86e"`
- `list_id` (`lists-get-a-list-item.path.list_id`; string, required) — The unique ID of the list.
  - maxLength: `32` · minLength: `32` · example: `"2c0fc9fa937b11eaa1b71c4d701ab86e"`
- `account_id` (`lists-get-a-list-item.path.account_id`; string, required) — The Account ID for this resource.
  - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf rules lists items get <item-id> \
    --list-id <list-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/rules/lists/$LIST_ID/items/$ITEM_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const item = await client.rules.lists.items.get('34b12448945f11eaa1b71c4d701ab86e', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  list_id: '2c0fc9fa937b11eaa1b71c4d701ab86e',
});

console.log(item);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
item = client.rules.lists.items.get(
    item_id="34b12448945f11eaa1b71c4d701ab86e",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    list_id="2c0fc9fa937b11eaa1b71c4d701ab86e",
)
print(item)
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
  item, err := client.Rules.Lists.Items.Get(
    context.TODO(),
    "2c0fc9fa937b11eaa1b71c4d701ab86e",
    "34b12448945f11eaa1b71c4d701ab86e",
    rules.ListItemGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", item)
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

data "cloudflare_list_item" "example_list_item" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  list_id = "2c0fc9fa937b11eaa1b71c4d701ab86e"
  item_id = "34b12448945f11eaa1b71c4d701ab86e"
}
```

## Responses

### 200

Get a list item response.

#### Example

```json
{
  "result": {
    "ip": "10.0.0.1",
    "comment": "Private IP address",
    "created_on": "2020-01-01T08:00:00Z",
    "id": "2c0fc9fa937b11eaa1b71c4d701ab86e",
    "modified_on": "2020-01-10T14:00:00Z"
  },
  "errors": [],
  "messages": [],
  "success": true
}
```

- `result` (`lists-get-a-list-item.response.200.result`; any of, required)
  - any of the following: `object`, `array<object>`
- `errors` (`lists-get-a-list-item.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`lists-get-a-list-item.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`lists-get-a-list-item.response.200.errors.message`; string, required)
- `messages` (`lists-get-a-list-item.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`lists-get-a-list-item.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`lists-get-a-list-item.response.200.messages.message`; string, required)
- `success` (`lists-get-a-list-item.response.200.success`; boolean, required) — Defines whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Get a list item response failure.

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

- `errors` (`lists-get-a-list-item.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`lists-get-a-list-item.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`lists-get-a-list-item.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`lists-get-a-list-item.response.4XX.success`; boolean, required) — Defines whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/rules/lists/items/methods/get/index.md
