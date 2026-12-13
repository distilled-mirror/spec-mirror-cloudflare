---
title: "Create a store"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a store

Path: API Reference › Secrets Store › Stores

`POST /accounts/{account_id}/secrets_store/stores`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/secrets_store/stores`

Creates a store in the account.

Accepted token permissions (at least one required): `Secrets Store Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`secrets-store-create.path.account_id`; string, required) — Account identifier.
  - maxLength: `32` · example: `"985e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `name` (`secrets-store-create.name`; string, required) — The name of the store.
  - example: `"service_x_keys"`

## Example request

```json
{
  "name": "service_x_keys"
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/secrets_store/stores \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"service_x_keys"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const store = await client.secretsStore.stores.create({
  account_id: '985e105f4ecef8ad9ca31a8372d0c353',
  name: 'service_x_keys',
});

console.log(store.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
store = client.secrets_store.stores.create(
    account_id="985e105f4ecef8ad9ca31a8372d0c353",
    name="service_x_keys",
)
print(store.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/secrets_store"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIKey("144c9defac04969c7bfad8efaa8ea194"),
    option.WithAPIEmail("user@example.com"),
  )
  store, err := client.SecretsStore.Stores.New(context.TODO(), secrets_store.StoreNewParams{
    AccountID: cloudflare.F("985e105f4ecef8ad9ca31a8372d0c353"),
    Name: cloudflare.F("service_x_keys"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", store.ID)
}

```

### Terraform

```terraform
resource "cloudflare_secrets_store" "example_secrets_store" {
  account_id = "985e105f4ecef8ad9ca31a8372d0c353"
  name = "service_x_keys"
}

# Import an existing cloudflare_secrets_store:
# terraform import cloudflare_secrets_store.example '<account_id>/<store_id>'
```

## Responses

### 200

Store details.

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
  "result": {
    "account_id": "985e105f4ecef8ad9ca31a8372d0c353",
    "created": "2023-09-21T18:56:32.624632Z",
    "id": "023e105f4ecef8ad9ca31a8372d0c353",
    "modified": "2023-09-21T18:56:32.624632Z",
    "name": "service_x_keys"
  }
}
```

- `errors` (`secrets-store-create.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`secrets-store-create.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`secrets-store-create.response.200.errors.message`; string, required)
  - `documentation_url` (`secrets-store-create.response.200.errors.documentation_url`; string, optional)
  - `source` (`secrets-store-create.response.200.errors.source`; object, optional)
    - `pointer` (`secrets-store-create.response.200.errors.source.pointer`; string, optional)
- `messages` (`secrets-store-create.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`secrets-store-create.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`secrets-store-create.response.200.messages.message`; string, required)
  - `documentation_url` (`secrets-store-create.response.200.messages.documentation_url`; string, optional)
  - `source` (`secrets-store-create.response.200.messages.source`; object, optional)
    - `pointer` (`secrets-store-create.response.200.messages.source.pointer`; string, optional)
- `success` (`secrets-store-create.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`secrets-store-create.response.200.result_info`; object, optional)
  - `count` (`secrets-store-create.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`secrets-store-create.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`secrets-store-create.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`secrets-store-create.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`secrets-store-create.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`secrets-store-create.response.200.result`; object, optional)
  - `created` (`secrets-store-create.response.200.result.created`; string, required) — When the secret was created.
    - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`
  - `id` (`secrets-store-create.response.200.result.id`; string, required) — Store Identifier.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `modified` (`secrets-store-create.response.200.result.modified`; string, required) — When the secret was modified.
    - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`
  - `name` (`secrets-store-create.response.200.result.name`; string, required) — The name of the store.
    - example: `"service_x_keys"`
  - `account_id` (`secrets-store-create.response.200.result.account_id`; string, optional) — Account Identifier.
    - maxLength: `32` · example: `"985e105f4ecef8ad9ca31a8372d0c353"`

### 4XX

Create store response failure.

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

- `errors` (`secrets-store-create.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`secrets-store-create.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`secrets-store-create.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`secrets-store-create.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/secrets-store/stores/methods/create/index.md
