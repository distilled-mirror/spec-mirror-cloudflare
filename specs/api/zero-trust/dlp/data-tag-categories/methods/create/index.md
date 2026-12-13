---
title: "Creates a new data tag category."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Creates a new data tag category.

Path: API Reference › Zero Trust › DLP › Data Tag Categories

`POST /accounts/{account_id}/dlp/data_tag_categories`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/data_tag_categories`

Creates a data tag category, optionally from a template.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-data-tag-categories-create.path.account_id`; string, required)

## Request body

_Required._

Attributes of the new data tag category.

- `name` (`dlp-data-tag-categories-create.name`; string, required)
- `description` (`dlp-data-tag-categories-create.description`; string, optional, nullable)
- `tags` (`dlp-data-tag-categories-create.tags`; array of object, optional) — Tags to create with the category. Mutually exclusive with `template_id`.
  - `name` (`dlp-data-tag-categories-create.tags.name`; string, required)
  - `description` (`dlp-data-tag-categories-create.tags.description`; string, optional, nullable)
- `template_id` (`dlp-data-tag-categories-create.template_id`; string, optional, nullable)
  - format: `uuid`

## Example request

```json
{
  "description": "string",
  "name": "string",
  "tags": [
    {
      "description": "string",
      "name": "string"
    }
  ],
  "template_id": "c6d67e98-83ea-49f0-8812-e4abae2b68bc"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust dlp data-tag-categories create \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/data_tag_categories \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"<name>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const dataTagCategory = await client.zeroTrust.dlp.dataTagCategories.create({
  account_id: 'account_id',
  name: 'name',
});

console.log(dataTagCategory.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
data_tag_category = client.zero_trust.dlp.data_tag_categories.create(
    account_id="account_id",
    name="name",
)
print(data_tag_category.id)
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
  dataTagCategory, err := client.ZeroTrust.DLP.DataTagCategories.New(context.TODO(), zero_trust.DLPDataTagCategoryNewParams{
    AccountID: cloudflare.F("account_id"),
    Name: cloudflare.F("name"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", dataTagCategory.ID)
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

Data tag category created successfully.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_at": "2019-08-24T14:15:22Z",
    "description": "string",
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "name": "string",
    "tags": [
      {
        "created_at": "2019-08-24T14:15:22Z",
        "description": "string",
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "name": "string",
        "updated_at": "2019-08-24T14:15:22Z"
      }
    ],
    "template_id": "c6d67e98-83ea-49f0-8812-e4abae2b68bc",
    "updated_at": "2019-08-24T14:15:22Z"
  }
}
```

- `errors` (`dlp-data-tag-categories-create.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-data-tag-categories-create.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-data-tag-categories-create.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-data-tag-categories-create.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-data-tag-categories-create.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-data-tag-categories-create.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-data-tag-categories-create.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-data-tag-categories-create.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-data-tag-categories-create.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-data-tag-categories-create.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-data-tag-categories-create.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-data-tag-categories-create.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-data-tag-categories-create.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-data-tag-categories-create.response.200.result`; object, optional)
  - `created_at` (`dlp-data-tag-categories-create.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `id` (`dlp-data-tag-categories-create.response.200.result.id`; string, required)
    - format: `uuid`
  - `name` (`dlp-data-tag-categories-create.response.200.result.name`; string, required)
  - `tags` (`dlp-data-tag-categories-create.response.200.result.tags`; array of object, required)
    - `created_at` (`dlp-data-tag-categories-create.response.200.result.tags.created_at`; string, required)
      - format: `date-time`
    - `id` (`dlp-data-tag-categories-create.response.200.result.tags.id`; string, required)
      - format: `uuid`
    - `name` (`dlp-data-tag-categories-create.response.200.result.tags.name`; string, required)
    - `updated_at` (`dlp-data-tag-categories-create.response.200.result.tags.updated_at`; string, required)
      - format: `date-time`
    - `description` (`dlp-data-tag-categories-create.response.200.result.tags.description`; string, optional, nullable)
  - `updated_at` (`dlp-data-tag-categories-create.response.200.result.updated_at`; string, required)
    - format: `date-time`
  - `description` (`dlp-data-tag-categories-create.response.200.result.description`; string, optional, nullable)
  - `template_id` (`dlp-data-tag-categories-create.response.200.result.template_id`; string, optional, nullable)
    - format: `uuid`

### 4XX

Data tag category creation failed.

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

- `errors` (`dlp-data-tag-categories-create.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-data-tag-categories-create.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-data-tag-categories-create.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-data-tag-categories-create.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/data-tag-categories/methods/create/index.md
