---
title: "Delete a single data tag category."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a single data tag category.

Path: API Reference › Zero Trust › DLP › Data Tag Categories

`DELETE /accounts/{account_id}/dlp/data_tag_categories/{category_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/data_tag_categories/{category_id}`

Deletes a data tag category and its tags.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-data-tag-categories-delete.path.account_id`; string, required)
- `category_id` (`dlp-data-tag-categories-delete.path.category_id`; string, required)
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf zero-trust dlp data-tag-categories delete <category-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/data_tag_categories/$CATEGORY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const dataTagCategory = await client.zeroTrust.dlp.dataTagCategories.delete(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: 'account_id' },
);

console.log(dataTagCategory);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
data_tag_category = client.zero_trust.dlp.data_tag_categories.delete(
    category_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
)
print(data_tag_category)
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
  dataTagCategory, err := client.ZeroTrust.DLP.DataTagCategories.Delete(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.DLPDataTagCategoryDeleteParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", dataTagCategory)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_dlp_data_tag_category" "example_zero_trust_dlp_data_tag_category" {
  account_id = "account_id"
  name = "name"
  description = "description"
}

# Import an existing cloudflare_zero_trust_dlp_data_tag_category:
# terraform import cloudflare_zero_trust_dlp_data_tag_category.example '<account_id>/<category_id>'
```

## Responses

### 200

Data tag category delete was successful.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {}
}
```

- `errors` (`dlp-data-tag-categories-delete.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-data-tag-categories-delete.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-data-tag-categories-delete.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-data-tag-categories-delete.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-data-tag-categories-delete.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-data-tag-categories-delete.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-data-tag-categories-delete.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-data-tag-categories-delete.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-data-tag-categories-delete.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-data-tag-categories-delete.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-data-tag-categories-delete.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-data-tag-categories-delete.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-data-tag-categories-delete.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-data-tag-categories-delete.response.200.result`; object, optional, nullable)

### 4XX

Data tag category delete failed.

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

- `errors` (`dlp-data-tag-categories-delete.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-data-tag-categories-delete.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-data-tag-categories-delete.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-data-tag-categories-delete.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/data-tag-categories/methods/delete/index.md
