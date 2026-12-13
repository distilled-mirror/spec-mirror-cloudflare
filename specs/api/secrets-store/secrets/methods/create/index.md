---
title: "Create a secret"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a secret

Path: API Reference › Secrets Store › Secrets

`POST /accounts/{account_id}/secrets_store/stores/{store_id}/secrets`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/secrets_store/stores/{store_id}/secrets`

Creates a secret in the account.

Accepted token permissions (at least one required): `Secrets Store Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`secrets-store-secret-create.path.account_id`; string, required) — Account identifier.
  - maxLength: `32` · example: `"985e105f4ecef8ad9ca31a8372d0c353"`
- `store_id` (`secrets-store-secret-create.path.store_id`; string, required) — Store identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `name` (`secrets-store-secret-create.name`; string, required) — The name of the secret.
  - example: `"MY_API_KEY"`
- `value` (`secrets-store-secret-create.value`; string, required) — The value of the secret. Maximum 64 KiB (65,536 bytes). Note that this is 'write only' - the API never returns this value; it exists only to create or modify secrets.
  - maxLength: `65536` · example: `"api-token-secret-123"`
- `comment` (`secrets-store-secret-create.comment`; string, optional) — Freeform text describing the secret.
  - example: `"info about my secret"`
- `scopes` (`secrets-store-secret-create.scopes`; array of string, optional) — The list of services that can use this secret. Omit it on create or duplicate to inherit the store's scopes. An empty list lets no service use the secret.
  - one of `"workers"`, `"ai_gateway"`, `"dex"`, `"access"`, `"containers"`, `"websearch"`, `"agents"` · example: `["workers","ai_gateway","dex","access","websearch"]`

## Example request

```json
[
  {
    "comment": "info about my secret",
    "name": "MY_API_KEY",
    "scopes": [
      "workers",
      "ai_gateway",
      "dex",
      "access",
      "websearch"
    ],
    "value": "api-token-secret-123"
  }
]
```

## Code samples

### cf CLI

```cf
cf secrets-store secrets create <store-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/secrets_store/stores/$STORE_ID/secrets \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '[{"name":"MY_API_KEY","value":"api-token-secret-123"}]'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const secretCreateResponse of client.secretsStore.stores.secrets.create(
  '023e105f4ecef8ad9ca31a8372d0c353',
  {
    account_id: '985e105f4ecef8ad9ca31a8372d0c353',
    body: [{ name: 'MY_API_KEY', value: 'api-token-secret-123' }],
  },
)) {
  console.log(secretCreateResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
page = client.secrets_store.stores.secrets.create(
    store_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="985e105f4ecef8ad9ca31a8372d0c353",
    body=[{
        "name": "MY_API_KEY",
        "value": "api-token-secret-123",
    }],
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
  "github.com/cloudflare/cloudflare-go/secrets_store"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIKey("144c9defac04969c7bfad8efaa8ea194"),
    option.WithAPIEmail("user@example.com"),
  )
  page, err := client.SecretsStore.Stores.Secrets.New(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    secrets_store.StoreSecretNewParams{
      AccountID: cloudflare.F("985e105f4ecef8ad9ca31a8372d0c353"),
      Body: []secrets_store.StoreSecretNewParamsBody{secrets_store.StoreSecretNewParamsBody{
        Name: cloudflare.F("MY_API_KEY"),
        Value: cloudflare.F("api-token-secret-123"),
      }},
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
resource "cloudflare_secrets_store_secret" "example_secrets_store_secret" {
  account_id = "985e105f4ecef8ad9ca31a8372d0c353"
  store_id = "023e105f4ecef8ad9ca31a8372d0c353"
  name = "MY_API_KEY"
  scopes = ["workers"]
  value = "my-secret-value"
}

# Import an existing cloudflare_secrets_store_secret:
# terraform import cloudflare_secrets_store_secret.example '<account_id>/<store_id>/<secret_id>'
```

## Responses

### 200

Secret detail.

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
      "comment": "info about my secret",
      "created": "2023-09-21T18:56:32.624632Z",
      "id": "3fd85f74b32742f1bff64a85009dda07",
      "modified": "2023-09-21T18:56:32.624632Z",
      "name": "MY_API_KEY",
      "scopes": [
        "workers",
        "ai_gateway",
        "dex",
        "access",
        "websearch"
      ],
      "status": "pending",
      "store_id": "023e105f4ecef8ad9ca31a8372d0c353"
    }
  ]
}
```

- `errors` (`secrets-store-secret-create.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`secrets-store-secret-create.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`secrets-store-secret-create.response.200.errors.message`; string, required)
  - `documentation_url` (`secrets-store-secret-create.response.200.errors.documentation_url`; string, optional)
  - `source` (`secrets-store-secret-create.response.200.errors.source`; object, optional)
    - `pointer` (`secrets-store-secret-create.response.200.errors.source.pointer`; string, optional)
- `messages` (`secrets-store-secret-create.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`secrets-store-secret-create.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`secrets-store-secret-create.response.200.messages.message`; string, required)
  - `documentation_url` (`secrets-store-secret-create.response.200.messages.documentation_url`; string, optional)
  - `source` (`secrets-store-secret-create.response.200.messages.source`; object, optional)
    - `pointer` (`secrets-store-secret-create.response.200.messages.source.pointer`; string, optional)
- `success` (`secrets-store-secret-create.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`secrets-store-secret-create.response.200.result_info`; object, optional)
  - `count` (`secrets-store-secret-create.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`secrets-store-secret-create.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`secrets-store-secret-create.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`secrets-store-secret-create.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`secrets-store-secret-create.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`secrets-store-secret-create.response.200.result`; array of object, optional)
  - `created` (`secrets-store-secret-create.response.200.result.created`; string, required) — When the secret was created.
    - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`
  - `id` (`secrets-store-secret-create.response.200.result.id`; string, required) — Secret identifier tag.
    - maxLength: `32` · example: `"3fd85f74b32742f1bff64a85009dda07"`
  - `modified` (`secrets-store-secret-create.response.200.result.modified`; string, required) — When the secret was modified.
    - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`
  - `name` (`secrets-store-secret-create.response.200.result.name`; string, required) — The name of the secret.
    - example: `"MY_API_KEY"`
  - `status` (`secrets-store-secret-create.response.200.result.status`; string, required)
    - one of `"pending"`, `"active"`, `"deleted"`
  - `store_id` (`secrets-store-secret-create.response.200.result.store_id`; string, required) — Store Identifier.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `comment` (`secrets-store-secret-create.response.200.result.comment`; string, optional) — Freeform text describing the secret.
    - example: `"info about my secret"`
  - `scopes` (`secrets-store-secret-create.response.200.result.scopes`; array of string, optional, nullable) — The list of services that can use this secret, or null when the secret inherits its store's scopes. Set it to null in a patch to inherit again. An empty list lets no service use the secret.
    - one of `"workers"`, `"ai_gateway"`, `"dex"`, `"access"`, `"containers"`, `"websearch"`, `"agents"` · example: `["workers","ai_gateway","dex","access","websearch"]`

### 4XX

Create secret response failure.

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

- `errors` (`secrets-store-secret-create.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`secrets-store-secret-create.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`secrets-store-secret-create.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`secrets-store-secret-create.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/secrets-store/secrets/methods/create/index.md
