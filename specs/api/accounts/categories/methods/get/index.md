---
title: "Get application category"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get application category

Path: API Reference › Accounts › Categories

`GET /accounts/{account_id}/resource-library/categories/{id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/resource-library/categories/{id}`

Retrieve an application category by its numeric ID.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`, `Resource Library Read`, `Resource Library Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`getResourceLibraryCategoryById.path.account_id`; string, required) — Account ID.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `id` (`getResourceLibraryCategoryById.path.id`; integer, required) — Application category ID.
  - format: `int64` · maximum: `4294967295` · minimum: `1` · example: `12`

## Code samples

### cf CLI

```cf
cf accounts categories get <id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/resource-library/categories/$ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const category = await client.zeroTrust.resourceLibrary.categories.get(12, {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(category.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
category = client.zero_trust.resource_library.categories.get(
    id=12,
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(category.id)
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
  category, err := client.ZeroTrust.ResourceLibrary.Categories.Get(
    context.TODO(),
    int64(12),
    zero_trust.ResourceLibraryCategoryGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", category.ID)
}

```

### Terraform

```terraform
data "cloudflare_zero_trust_resource_library_category" "example_zero_trust_resource_library_category" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  id = 12
}
```

## Responses

### 200

Get application category by id response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_at": "2025-01-01T00:00:00Z",
    "description": "Category description",
    "id": 12,
    "name": "Category name"
  }
}
```

- `errors` (`getResourceLibraryCategoryById.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`getResourceLibraryCategoryById.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`getResourceLibraryCategoryById.response.200.errors.message`; string, required)
  - `documentation_url` (`getResourceLibraryCategoryById.response.200.errors.documentation_url`; string, optional)
  - `source` (`getResourceLibraryCategoryById.response.200.errors.source`; object, optional)
    - `pointer` (`getResourceLibraryCategoryById.response.200.errors.source.pointer`; string, optional)
- `messages` (`getResourceLibraryCategoryById.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`getResourceLibraryCategoryById.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`getResourceLibraryCategoryById.response.200.messages.message`; string, required)
  - `documentation_url` (`getResourceLibraryCategoryById.response.200.messages.documentation_url`; string, optional)
  - `source` (`getResourceLibraryCategoryById.response.200.messages.source`; object, optional)
    - `pointer` (`getResourceLibraryCategoryById.response.200.messages.source.pointer`; string, optional)
- `success` (`getResourceLibraryCategoryById.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`getResourceLibraryCategoryById.response.200.result`; object, optional)
  - `created_at` (`getResourceLibraryCategoryById.response.200.result.created_at`; string, required) — Returns the category creation time.
    - example: `"2025-01-01T00:00:00Z"`
  - `description` (`getResourceLibraryCategoryById.response.200.result.description`; string, required) — Returns the category description.
    - example: `"Category description"`
  - `id` (`getResourceLibraryCategoryById.response.200.result.id`; integer, required) — Numeric identifier for an application category.
    - format: `int64` · maximum: `4294967295` · minimum: `1` · example: `12`
  - `name` (`getResourceLibraryCategoryById.response.200.result.name`; string, required) — Returns the category name.
    - example: `"Category name"`

### 4XX

Get application category by id response failure.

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

- `errors` (`getResourceLibraryCategoryById.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`getResourceLibraryCategoryById.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`getResourceLibraryCategoryById.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`getResourceLibraryCategoryById.response.4XX.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/categories/methods/get/index.md
