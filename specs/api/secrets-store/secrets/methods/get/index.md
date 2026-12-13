---
title: "Get a secret by ID"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a secret by ID

Path: API Reference › Secrets Store › Secrets

`GET /accounts/{account_id}/secrets_store/stores/{store_id}/secrets/{secret_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/secrets_store/stores/{store_id}/secrets/{secret_id}`

Returns details of a single secret.

Accepted token permissions (at least one required): `Secrets Store Write`, `Secrets Store Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`secrets-store-get-by-id.path.account_id`; string, required) — Account identifier.
  - maxLength: `32` · example: `"985e105f4ecef8ad9ca31a8372d0c353"`
- `store_id` (`secrets-store-get-by-id.path.store_id`; string, required) — Store identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `secret_id` (`secrets-store-get-by-id.path.secret_id`; string, required) — Secret identifier.
  - maxLength: `32` · example: `"3fd85f74b32742f1bff64a85009dda07"`

## Code samples

### cf CLI

```cf
cf secrets-store secrets get <secret-id> \
    --store-id <store-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/secrets_store/stores/$STORE_ID/secrets/$SECRET_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const secret = await client.secretsStore.stores.secrets.get('3fd85f74b32742f1bff64a85009dda07', {
  account_id: '985e105f4ecef8ad9ca31a8372d0c353',
  store_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(secret.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
secret = client.secrets_store.stores.secrets.get(
    secret_id="3fd85f74b32742f1bff64a85009dda07",
    account_id="985e105f4ecef8ad9ca31a8372d0c353",
    store_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(secret.id)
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
  secret, err := client.SecretsStore.Stores.Secrets.Get(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    "3fd85f74b32742f1bff64a85009dda07",
    secrets_store.StoreSecretGetParams{
      AccountID: cloudflare.F("985e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", secret.ID)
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

data "cloudflare_secrets_store_secret" "example_secrets_store_secret" {
  account_id = "985e105f4ecef8ad9ca31a8372d0c353"
  store_id = "023e105f4ecef8ad9ca31a8372d0c353"
  secret_id = "3fd85f74b32742f1bff64a85009dda07"
}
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
  "result": {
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
}
```

- `errors` (`secrets-store-get-by-id.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`secrets-store-get-by-id.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`secrets-store-get-by-id.response.200.errors.message`; string, required)
  - `documentation_url` (`secrets-store-get-by-id.response.200.errors.documentation_url`; string, optional)
  - `source` (`secrets-store-get-by-id.response.200.errors.source`; object, optional)
    - `pointer` (`secrets-store-get-by-id.response.200.errors.source.pointer`; string, optional)
- `messages` (`secrets-store-get-by-id.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`secrets-store-get-by-id.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`secrets-store-get-by-id.response.200.messages.message`; string, required)
  - `documentation_url` (`secrets-store-get-by-id.response.200.messages.documentation_url`; string, optional)
  - `source` (`secrets-store-get-by-id.response.200.messages.source`; object, optional)
    - `pointer` (`secrets-store-get-by-id.response.200.messages.source.pointer`; string, optional)
- `success` (`secrets-store-get-by-id.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`secrets-store-get-by-id.response.200.result`; object, optional)
  - `created` (`secrets-store-get-by-id.response.200.result.created`; string, required) — When the secret was created.
    - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`
  - `id` (`secrets-store-get-by-id.response.200.result.id`; string, required) — Secret identifier tag.
    - maxLength: `32` · example: `"3fd85f74b32742f1bff64a85009dda07"`
  - `modified` (`secrets-store-get-by-id.response.200.result.modified`; string, required) — When the secret was modified.
    - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`
  - `name` (`secrets-store-get-by-id.response.200.result.name`; string, required) — The name of the secret.
    - example: `"MY_API_KEY"`
  - `status` (`secrets-store-get-by-id.response.200.result.status`; string, required)
    - one of `"pending"`, `"active"`, `"deleted"`
  - `store_id` (`secrets-store-get-by-id.response.200.result.store_id`; string, required) — Store Identifier.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `comment` (`secrets-store-get-by-id.response.200.result.comment`; string, optional) — Freeform text describing the secret.
    - example: `"info about my secret"`
  - `scopes` (`secrets-store-get-by-id.response.200.result.scopes`; array of string, optional, nullable) — The list of services that can use this secret, or null when the secret inherits its store's scopes. Set it to null in a patch to inherit again. An empty list lets no service use the secret.
    - one of `"workers"`, `"ai_gateway"`, `"dex"`, `"access"`, `"containers"`, `"websearch"`, `"agents"` · example: `["workers","ai_gateway","dex","access","websearch"]`

### 4XX

Get secret response failure.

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

- `errors` (`secrets-store-get-by-id.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`secrets-store-get-by-id.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`secrets-store-get-by-id.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`secrets-store-get-by-id.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/secrets-store/secrets/methods/get/index.md
