---
title: "List account audit log product categories (Version 2)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List account audit log product categories (Version 2)

Path: API Reference › Accounts › Logs › Audit

`GET /accounts/{account_id}/logs/audit/product_categories`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/logs/audit/product_categories`

Lists the available audit log product categories and the resource products each one expands to. Use these values with the product_category filter on the account audit logs endpoint.

Accepted token permissions (at least one required): `Audit Logs Read`, `Account Settings Write`, `Account Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`audit-logs-v2-list-account-product-categories.path.account_id`; string, required) — The unique id that identifies the account.
  - example: `"a67e14daa5f8dceeb91fe5449ba496ef"`

## Code samples

### cf CLI

```cf
cf accounts logs audit product-categories
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/logs/audit/product_categories \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const auditProductCategoriesResponse of client.accounts.logs.audit.productCategories({
  account_id: 'a67e14daa5f8dceeb91fe5449ba496ef',
})) {
  console.log(auditProductCategoriesResponse.label);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.accounts.logs.audit.product_categories(
    account_id="a67e14daa5f8dceeb91fe5449ba496ef",
)
page = page.result[0]
print(page.label)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/accounts"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Accounts.Logs.Audit.ProductCategories(context.TODO(), accounts.LogAuditProductCategoriesParams{
    AccountID: cloudflare.F("a67e14daa5f8dceeb91fe5449ba496ef"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List account audit log product categories successful response

#### Example

```json
{
  "errors": [],
  "result": [
    {
      "label": "Zero Trust",
      "products": [
        {
          "label": "Gateway",
          "value": "gateway"
        }
      ],
      "value": "zerotrust"
    }
  ],
  "success": true
}
```

- `errors` (`audit-logs-v2-list-account-product-categories.response.200.errors`; array of object, optional)
  - example: `[]`
  - `message` (`audit-logs-v2-list-account-product-categories.response.200.errors.message`; string, required)
- `result` (`audit-logs-v2-list-account-product-categories.response.200.result`; array of object, optional)
  - `label` (`audit-logs-v2-list-account-product-categories.response.200.result.label`; string, optional) — A human-readable label for the product category.
    - example: `"Zero Trust"`
  - `products` (`audit-logs-v2-list-account-product-categories.response.200.result.products`; array of object, optional) — The resource products that the product category expands to.
    - `label` (`audit-logs-v2-list-account-product-categories.response.200.result.products.label`; string, optional) — A human-readable label for the product.
      - example: `"Gateway"`
    - `value` (`audit-logs-v2-list-account-product-categories.response.200.result.products.value`; string, optional) — The resource_product value that the product category expands to.
      - example: `"gateway"`
  - `value` (`audit-logs-v2-list-account-product-categories.response.200.result.value`; string, optional) — The product category identifier used with the product_category filter.
    - example: `"zerotrust"`
- `success` (`audit-logs-v2-list-account-product-categories.response.200.success`; boolean, optional) — Indicates whether the API call was successful
  - one of `true` · example: `true`

### 4XX

List account audit log product categories failed response

#### Example

```json
{
  "errors": [
    {
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "success": false
}
```

- `errors` (`audit-logs-v2-list-account-product-categories.response.4XX.errors`; array of object, required) — A list of error messages.
  - `message` (`audit-logs-v2-list-account-product-categories.response.4XX.errors.message`; string, required) — A text description of this message.
    - example: `"No route for the URI"`
- `success` (`audit-logs-v2-list-account-product-categories.response.4XX.success`; boolean, required) — Indicates whether the API call was failed
  - one of `false` · example: `false`
- `messages` (`audit-logs-v2-list-account-product-categories.response.4XX.messages`; array of object, optional)
  - example: `[]`
  - `message` (`audit-logs-v2-list-account-product-categories.response.4XX.messages.message`; string, optional)


Source: https://docs.cf-api-docs.workers.dev/api/accounts/logs/audit/methods/product-categories/index.md
