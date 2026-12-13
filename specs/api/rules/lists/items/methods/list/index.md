---
title: "Get list items"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get list items

Path: API Reference › Rules › Lists › Items

`GET /accounts/{account_id}/rules/lists/{list_id}/items`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/rules/lists/{list_id}/items`

Fetches all the items in the list.

Accepted token permissions (at least one required): `Account Filter Lists Edit`, `Account Filter Lists Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `list_id` (`lists-get-list-items.path.list_id`; string, required) — The unique ID of the list.
  - maxLength: `32` · minLength: `32` · example: `"2c0fc9fa937b11eaa1b71c4d701ab86e"`
- `account_id` (`lists-get-list-items.path.account_id`; string, required) — The Account ID for this resource.
  - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `cursor` (`lists-get-list-items.query.cursor`; string, optional) — The pagination cursor. An opaque string token that indicates where to continue when requesting the next/previous set of records. The response provides cursor values under `result_info.cursors`. You should make no assumptions about a cursor's content or length.
  - example: `"zzz"`
- `per_page` (`lists-get-list-items.query.per_page`; integer, optional) — Amount of results to include in each paginated response. A non-negative 32 bit integer.
  - maximum: `500` · minimum: `1`
- `search` (`lists-get-list-items.query.search`; string, optional) — A search query to filter returned items. Its meaning depends on the list type: IP addresses must start with the provided string, hostnames and bulk redirects must contain the string, and ASNs must match the string exactly.
  - example: `"1.1.1."`

## Code samples

### cf CLI

```cf
cf rules lists items list \
    --list-id <list-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/rules/lists/$LIST_ID/items \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const itemListResponse of client.rules.lists.items.list(
  '2c0fc9fa937b11eaa1b71c4d701ab86e',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
)) {
  console.log(itemListResponse);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.rules.lists.items.list(
    list_id="2c0fc9fa937b11eaa1b71c4d701ab86e",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page)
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
  page, err := client.Rules.Lists.Items.List(
    context.TODO(),
    "2c0fc9fa937b11eaa1b71c4d701ab86e",
    rules.ListItemListParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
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

data "cloudflare_list_items" "example_list_items" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  list_id = "2c0fc9fa937b11eaa1b71c4d701ab86e"
  per_page = 1
  search = "1.1.1."
}
```

## Responses

### 200

Get list items response.

#### Example

```json
{
  "result": {
    "0": {
      "ip": "10.0.0.1",
      "comment": "Private IP address",
      "created_on": "2020-01-01T08:00:00Z",
      "id": "2c0fc9fa937b11eaa1b71c4d701ab86e",
      "modified_on": "2020-01-10T14:00:00Z"
    }
  },
  "result_info": {
    "cursors": {
      "after": "yyy",
      "before": "xxx"
    }
  },
  "errors": [],
  "messages": [],
  "success": true
}
```

- `result` (`lists-get-list-items.response.200.result`; any of, required)
  - any of the following: `object`, `array<object>`
- `errors` (`lists-get-list-items.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`lists-get-list-items.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`lists-get-list-items.response.200.errors.message`; string, required)
- `messages` (`lists-get-list-items.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`lists-get-list-items.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`lists-get-list-items.response.200.messages.message`; string, required)
- `success` (`lists-get-list-items.response.200.success`; boolean, required) — Defines whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`lists-get-list-items.response.200.result_info`; object, optional)
  - `cursors` (`lists-get-list-items.response.200.result_info.cursors`; object, optional) — Pagination cursors for the list of items. Pass a value as the `cursor` query parameter to request the next or previous set of records. Cursors are opaque string tokens; make no assumptions about their content or length.
    - `after` (`lists-get-list-items.response.200.result_info.cursors.after`; string, optional) — The pagination cursor for the next set of records. An opaque string token; make no assumptions about its content or length.
      - example: `"yyy"`
    - `before` (`lists-get-list-items.response.200.result_info.cursors.before`; string, optional) — The pagination cursor for the previous set of records. An opaque string token; make no assumptions about its content or length.
      - example: `"xxx"`

### 4XX

Get list items response failure.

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

- `errors` (`lists-get-list-items.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`lists-get-list-items.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`lists-get-list-items.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`lists-get-list-items.response.4XX.success`; boolean, required) — Defines whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/rules/lists/items/methods/list/index.md
