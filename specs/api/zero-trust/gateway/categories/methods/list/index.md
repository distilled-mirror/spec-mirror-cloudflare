---
title: "List categories"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List categories

Path: API Reference › Zero Trust › Gateway › Categories

`GET /accounts/{account_id}/gateway/categories`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/gateway/categories`

List all categories.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`zero-trust-gateway-categories-list-categories.path.account_id`; string, required) — Provide the identifier string.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf zero-trust gateway categories list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/categories \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const category of client.zeroTrust.gateway.categories.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(category.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.gateway.categories.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  page, err := client.ZeroTrust.Gateway.Categories.List(context.TODO(), zero_trust.GatewayCategoryListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_zero_trust_gateway_categories_list" "example_zero_trust_gateway_categories_list" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

List categories response.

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
      "beta": false,
      "class": "premium",
      "description": "Sites related to educational content that are not included in other categories such as Science, Technology or Educational institutions.",
      "id": 0,
      "name": "Education",
      "subcategories": [
        {
          "beta": false,
          "class": "premium",
          "description": "Sites related to educational content that are not included in other categories such as Science, Technology or Educational institutions.",
          "id": 0,
          "name": "Education"
        }
      ]
    }
  ]
}
```

- `errors` (`zero-trust-gateway-categories-list-categories.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-categories-list-categories.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-categories-list-categories.response.200.errors.message`; string, required)
- `messages` (`zero-trust-gateway-categories-list-categories.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-categories-list-categories.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-categories-list-categories.response.200.messages.message`; string, required)
- `success` (`zero-trust-gateway-categories-list-categories.response.200.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`zero-trust-gateway-categories-list-categories.response.200.result_info`; object, optional)
  - `count` (`zero-trust-gateway-categories-list-categories.response.200.result_info.count`; number, optional) — Indicate the total number of results for the requested service.
    - example: `1`
  - `page` (`zero-trust-gateway-categories-list-categories.response.200.result_info.page`; number, optional) — Indicate the current page within a paginated list of results.
    - example: `1`
  - `per_page` (`zero-trust-gateway-categories-list-categories.response.200.result_info.per_page`; number, optional) — Indicate the number of results per page.
    - example: `20`
  - `total_count` (`zero-trust-gateway-categories-list-categories.response.200.result_info.total_count`; number, optional) — Indicate the total results available without any search parameters.
    - example: `2000`
- `result` (`zero-trust-gateway-categories-list-categories.response.200.result`; array of object, optional)
  - `beta` (`zero-trust-gateway-categories-list-categories.response.200.result.beta`; boolean, optional) — Indicate whether the category is in beta and subject to change.
    - example: `false`
  - `class` (`zero-trust-gateway-categories-list-categories.response.200.result.class`; string, optional) — Specify which account types can create policies for this category. `blocked` Blocks unconditionally for all accounts. `removalPending` Allows removal from policies but disables addition. `noBlock` Prevents blocking.
    - one of `"free"`, `"premium"`, `"blocked"`, `"removalPending"`, `"noBlock"` · example: `"premium"`
  - `description` (`zero-trust-gateway-categories-list-categories.response.200.result.description`; string, optional) — Provide a short summary of domains in the category.
    - example: `"Sites related to educational content that are not included in other categories such as Science, Technology or Educational institutions."`
  - `id` (`zero-trust-gateway-categories-list-categories.response.200.result.id`; integer, optional) — Identify this category. Only one category per ID.
  - `name` (`zero-trust-gateway-categories-list-categories.response.200.result.name`; string, optional) — Specify the category name.
    - example: `"Education"`
  - `subcategories` (`zero-trust-gateway-categories-list-categories.response.200.result.subcategories`; array of object, optional) — Provide all subcategories for this category.
    - `beta` (`zero-trust-gateway-categories-list-categories.response.200.result.subcategories.beta`; boolean, optional) — Indicate whether the category is in beta and subject to change.
      - example: `false`
    - `class` (`zero-trust-gateway-categories-list-categories.response.200.result.subcategories.class`; string, optional) — Specify which account types can create policies for this category. `blocked` Blocks unconditionally for all accounts. `removalPending` Allows removal from policies but disables addition. `noBlock` Prevents blocking.
      - one of `"free"`, `"premium"`, `"blocked"`, `"removalPending"`, `"noBlock"` · example: `"premium"`
    - `description` (`zero-trust-gateway-categories-list-categories.response.200.result.subcategories.description`; string, optional) — Provide a short summary of domains in the category.
      - example: `"Sites related to educational content that are not included in other categories such as Science, Technology or Educational institutions."`
    - `id` (`zero-trust-gateway-categories-list-categories.response.200.result.subcategories.id`; integer, optional) — Identify this category. Only one category per ID.
    - `name` (`zero-trust-gateway-categories-list-categories.response.200.result.subcategories.name`; string, optional) — Specify the category name.
      - example: `"Education"`

### 4XX

List categories response failure.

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

- `errors` (`zero-trust-gateway-categories-list-categories.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-gateway-categories-list-categories.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-categories-list-categories.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-categories-list-categories.response.4XX.messages.message`; string, required)
- `result` (`zero-trust-gateway-categories-list-categories.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-gateway-categories-list-categories.response.4XX.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/gateway/categories/methods/list/index.md
