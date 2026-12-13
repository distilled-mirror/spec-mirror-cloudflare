---
title: "Get Zero Trust list items"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Zero Trust list items

Path: API Reference › Zero Trust › Gateway › Lists › Items

`GET /accounts/{account_id}/gateway/lists/{list_id}/items`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/gateway/lists/{list_id}/items`

Fetch all items in a single Zero Trust list.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `list_id` (`zero-trust-lists-zero-trust-list-items.path.list_id`; string, required) — Identify the API resource with a UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `account_id` (`zero-trust-lists-zero-trust-list-items.path.account_id`; string, required) — Specify the Cloudflare account identifier.
  - example: `"699d98642c564d2e855e9661899b7252"`

## Query parameters

- `page` (`zero-trust-lists-zero-trust-list-items.query.page`; integer, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`zero-trust-lists-zero-trust-list-items.query.per_page`; integer, optional) — Number of items per page.
  - maximum: `1000` · minimum: `1` · default: `50`

## Code samples

### cf CLI

```cf
cf zero-trust gateway lists items list \
    --list-id <list-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/lists/$LIST_ID/items \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const gatewayItem of client.zeroTrust.gateway.lists.items.list(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: '699d98642c564d2e855e9661899b7252' },
)) {
  console.log(gatewayItem.created_at);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.gateway.lists.items.list(
    list_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="699d98642c564d2e855e9661899b7252",
)
page = page.result[0]
print(page.created_at)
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
  page, err := client.ZeroTrust.Gateway.Lists.Items.List(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.GatewayListItemListParams{
      AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Get Zero Trust list items response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  },
  "result": [
    {
      "created_at": "2014-01-01T05:20:00.12345Z",
      "description": "Austin office IP",
      "value": "8GE8721REF"
    }
  ]
}
```

- `errors` (`zero-trust-lists-zero-trust-list-items.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-lists-zero-trust-list-items.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-lists-zero-trust-list-items.response.200.errors.message`; string, required)
- `messages` (`zero-trust-lists-zero-trust-list-items.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-lists-zero-trust-list-items.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-lists-zero-trust-list-items.response.200.messages.message`; string, required)
- `success` (`zero-trust-lists-zero-trust-list-items.response.200.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`zero-trust-lists-zero-trust-list-items.response.200.result_info`; object, optional)
  - `count` (`zero-trust-lists-zero-trust-list-items.response.200.result_info.count`; number, optional) — Shows the total results returned based on your search parameters.
    - example: `1`
  - `page` (`zero-trust-lists-zero-trust-list-items.response.200.result_info.page`; number, optional) — Show the current page within paginated list of results.
    - example: `1`
  - `per_page` (`zero-trust-lists-zero-trust-list-items.response.200.result_info.per_page`; number, optional) — Show the number of results per page of results.
    - example: `20`
  - `total_count` (`zero-trust-lists-zero-trust-list-items.response.200.result_info.total_count`; number, optional) — Show the total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`zero-trust-lists-zero-trust-list-items.response.200.result_info.total_pages`; number, optional) — Indicate the total number of pages.
    - example: `100`
- `result` (`zero-trust-lists-zero-trust-list-items.response.200.result`; array of object, optional) — Provide the list items.
  - `created_at` (`zero-trust-lists-zero-trust-list-items.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `description` (`zero-trust-lists-zero-trust-list-items.response.200.result.description`; string, optional) — Provide the list item description (optional).
    - minimum: `0` · example: `"Austin office IP"`
  - `value` (`zero-trust-lists-zero-trust-list-items.response.200.result.value`; string, optional) — Specify the item value.
    - example: `"8GE8721REF"`

### 4XX

Get Zero Trust list items response failure.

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

- `errors` (`zero-trust-lists-zero-trust-list-items.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-lists-zero-trust-list-items.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-lists-zero-trust-list-items.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-lists-zero-trust-list-items.response.4XX.messages.message`; string, required)
- `result` (`zero-trust-lists-zero-trust-list-items.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-lists-zero-trust-list-items.response.4XX.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/gateway/lists/items/methods/list/index.md
