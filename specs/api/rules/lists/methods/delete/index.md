---
title: "Delete a list"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a list

Path: API Reference › Rules › Lists

`DELETE /accounts/{account_id}/rules/lists/{list_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/rules/lists/{list_id}`

Deletes a specific list and all its items.

Accepted token permissions (at least one required): `Account Filter Lists Edit`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `list_id` (`lists-delete-a-list.path.list_id`; string, required) — The unique ID of the list.
  - maxLength: `32` · minLength: `32` · example: `"2c0fc9fa937b11eaa1b71c4d701ab86e"`
- `account_id` (`lists-delete-a-list.path.account_id`; string, required) — The Account ID for this resource.
  - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf rules lists delete <list-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/rules/lists/$LIST_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const list = await client.rules.lists.delete('2c0fc9fa937b11eaa1b71c4d701ab86e', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(list.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
list = client.rules.lists.delete(
    list_id="2c0fc9fa937b11eaa1b71c4d701ab86e",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(list.id)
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
  list, err := client.Rules.Lists.Delete(
    context.TODO(),
    "2c0fc9fa937b11eaa1b71c4d701ab86e",
    rules.ListDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", list.ID)
}

```

### Terraform

```terraform
resource "cloudflare_list" "example_list" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  kind = "ip"
  name = "list1"
  description = "This is a note"

  items = [
    {
      ip = "1.1.1.1"
    },
    {
      ip = "1.1.1.2"
    },
    {
      ip = "1.1.1.3"
    }
  ]
}

# Import an existing cloudflare_list:
# terraform import cloudflare_list.example '<account_id>/<list_id>'
```

## Responses

### 200

Delete a list response.

#### Example

```json
{
  "result": {
    "id": "2c0fc9fa937b11eaa1b71c4d701ab86e"
  },
  "errors": [],
  "messages": [],
  "success": true
}
```

- `result` (`lists-delete-a-list.response.200.result`; any of, required)
  - any of the following: `object`, `array<object>`
- `errors` (`lists-delete-a-list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`lists-delete-a-list.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`lists-delete-a-list.response.200.errors.message`; string, required)
- `messages` (`lists-delete-a-list.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`lists-delete-a-list.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`lists-delete-a-list.response.200.messages.message`; string, required)
- `success` (`lists-delete-a-list.response.200.success`; boolean, required) — Defines whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Delete a list response failure.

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

- `errors` (`lists-delete-a-list.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`lists-delete-a-list.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`lists-delete-a-list.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`lists-delete-a-list.response.4XX.success`; boolean, required) — Defines whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/rules/lists/methods/delete/index.md
