---
title: "List Zero Trust lists"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Zero Trust lists

Path: API Reference › Zero Trust › Gateway › Lists

`GET /accounts/{account_id}/gateway/lists`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/gateway/lists`

Fetch all Zero Trust lists for an account.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`zero-trust-lists-list-zero-trust-lists.path.account_id`; string, required) — Specify the Cloudflare account identifier.
  - example: `"699d98642c564d2e855e9661899b7252"`

## Query parameters

- `type` (`zero-trust-lists-list-zero-trust-lists.query.type`; string, optional, deprecated) — Specify the list type.
  - one of `"SERIAL"`, `"URL"`, `"DOMAIN"`, `"EMAIL"`, `"IP"`, `"CATEGORY"`, `"LOCATION"`, `"DEVICE"`, `"AAGUID"` · example: `"SERIAL"`
- `filter` (`zero-trust-lists-list-zero-trust-lists.query.filter`; array\<any of\>, optional) — Filter the returned lists by one or more `field:value` pairs. Repeat the parameter to apply multiple filters; they are combined with logical AND (a list must satisfy every filter to be returned). Supported fields and their matching behaviour: * `name` — case-insensitive substring match on the list name. * `id` — substring match on the list ID (UUID), with or without dashes. * `type` — exact match on the list type. Supersedes the legacy `type` query parameter when both are supplied. Must be one of the valid type values. * `item_count` — exact integer match on the number of items in the list. Each entry must match one of the per-field patterns below: the field must be one of `name`, `id`, `type`, or `item_count`; `name`/`id` accept any value, `type` is restricted to the valid list type values, and `item_count` must be a non-negative integer.
  - any of the following: `string`, `string`, `string`, `string`
- `search` (`zero-trust-lists-list-zero-trust-lists.query.search`; string, optional) — Case-insensitive substring match on the list name or description. When combined with `filter`, both must match (logical AND).
- `order_by` (`zero-trust-lists-list-zero-trust-lists.query.order_by`; string, optional) — Field to sort the returned lists by. When omitted, results are ordered by `created_at` in ascending order (i.e. creation order) for backwards compatibility. Supported values: * `name` — sort alphabetically by list name. * `created_at` — sort by creation time; defaults to descending unless `direction` is set. * `updated_at` — sort by last-modified time; defaults to descending unless `direction` is set. * `item_count` — sort by number of items in the list.
  - one of `"name"`, `"created_at"`, `"updated_at"`, `"item_count"`
- `direction` (`zero-trust-lists-list-zero-trust-lists.query.direction`; string, optional) — Sort direction. Applies to the field named in `order_by`; when `order_by` is omitted it applies to the default `created_at` ordering. When `direction` is omitted the default is field-specific: explicitly choosing `created_at` or `updated_at` defaults to descending (newest first); `name` and `item_count` default to ascending; and the default `created_at` ordering used when `order_by` is omitted is ascending (for backwards compatibility). * `asc` — ascending. * `desc` — descending.
  - one of `"asc"`, `"desc"`

## Code samples

### cf CLI

```cf
cf zero-trust gateway lists list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/lists \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const gatewayList of client.zeroTrust.gateway.lists.list({
  account_id: '699d98642c564d2e855e9661899b7252',
})) {
  console.log(gatewayList.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.gateway.lists.list(
    account_id="699d98642c564d2e855e9661899b7252",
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
  page, err := client.ZeroTrust.Gateway.Lists.List(context.TODO(), zero_trust.GatewayListListParams{
    AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_zero_trust_list" "example_zero_trust_list" {
  account_id = "699d98642c564d2e855e9661899b7252"
  list_id = "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
}

data "cloudflare_zero_trust_lists" "example_zero_trust_lists" {
  account_id = "699d98642c564d2e855e9661899b7252"
  direction = "asc"
  filter = ["string"]
  order_by = "name"
  search = "search"
  type = "SERIAL"
}
```

## Responses

### 200

List Zero Trust lists response.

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
    "total_count": 2000
  },
  "result": [
    {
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
  ]
}
```

- `errors` (`zero-trust-lists-list-zero-trust-lists.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-lists-list-zero-trust-lists.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-lists-list-zero-trust-lists.response.200.errors.message`; string, required)
- `messages` (`zero-trust-lists-list-zero-trust-lists.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-lists-list-zero-trust-lists.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-lists-list-zero-trust-lists.response.200.messages.message`; string, required)
- `success` (`zero-trust-lists-list-zero-trust-lists.response.200.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`zero-trust-lists-list-zero-trust-lists.response.200.result_info`; object, optional)
  - `count` (`zero-trust-lists-list-zero-trust-lists.response.200.result_info.count`; number, optional) — Indicate the total number of results for the requested service.
    - example: `1`
  - `page` (`zero-trust-lists-list-zero-trust-lists.response.200.result_info.page`; number, optional) — Indicate the current page within a paginated list of results.
    - example: `1`
  - `per_page` (`zero-trust-lists-list-zero-trust-lists.response.200.result_info.per_page`; number, optional) — Indicate the number of results per page.
    - example: `20`
  - `total_count` (`zero-trust-lists-list-zero-trust-lists.response.200.result_info.total_count`; number, optional) — Indicate the total results available without any search parameters.
    - example: `2000`
- `result` (`zero-trust-lists-list-zero-trust-lists.response.200.result`; array of object, optional)
  - `count` (`zero-trust-lists-list-zero-trust-lists.response.200.result.count`; number, optional) — Indicate the number of items in the list.
    - example: `20`
  - `created_at` (`zero-trust-lists-list-zero-trust-lists.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `description` (`zero-trust-lists-list-zero-trust-lists.response.200.result.description`; string, optional) — Provide the list description.
    - example: `"The serial numbers for administrators"`
  - `id` (`zero-trust-lists-list-zero-trust-lists.response.200.result.id`; string, optional) — Identify the API resource with a UUID.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `items` (`zero-trust-lists-list-zero-trust-lists.response.200.result.items`; array of object, optional) — Provide the list items.
    - `created_at` (`zero-trust-lists-list-zero-trust-lists.response.200.result.items.created_at`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `description` (`zero-trust-lists-list-zero-trust-lists.response.200.result.items.description`; string, optional) — Provide the list item description (optional).
      - minimum: `0` · example: `"Austin office IP"`
    - `value` (`zero-trust-lists-list-zero-trust-lists.response.200.result.items.value`; string, optional) — Specify the item value.
      - example: `"8GE8721REF"`
  - `name` (`zero-trust-lists-list-zero-trust-lists.response.200.result.name`; string, optional) — Specify the list name.
    - example: `"Admin Serial Numbers"`
  - `type` (`zero-trust-lists-list-zero-trust-lists.response.200.result.type`; string, optional) — Specify the list type.
    - one of `"SERIAL"`, `"URL"`, `"DOMAIN"`, `"EMAIL"`, `"IP"`, `"CATEGORY"`, `"LOCATION"`, `"DEVICE"`, `"AAGUID"` · example: `"SERIAL"`
  - `updated_at` (`zero-trust-lists-list-zero-trust-lists.response.200.result.updated_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

### 4XX

List Zero Trust lists response failure.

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

- `errors` (`zero-trust-lists-list-zero-trust-lists.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-lists-list-zero-trust-lists.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-lists-list-zero-trust-lists.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-lists-list-zero-trust-lists.response.4XX.messages.message`; string, required)
- `result` (`zero-trust-lists-list-zero-trust-lists.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-lists-list-zero-trust-lists.response.4XX.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/gateway/lists/methods/list/index.md
