---
title: "Delete a store"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a store

Path: API Reference › Secrets Store › Stores

`DELETE /accounts/{account_id}/secrets_store/stores/{store_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/secrets_store/stores/{store_id}`

Deletes a single store. By default, a store that still contains secrets
cannot be deleted and returns HTTP 409 (Conflict) with the "store_not_empty"
error. Pass `force=true` to cascade-delete all secrets in the store.
Empty stores are always deleted regardless of the force parameter.

Accepted token permissions (at least one required): `Secrets Store Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`secrets-store-delete-by-id.path.account_id`; string, required) — Account identifier.
  - maxLength: `32` · example: `"985e105f4ecef8ad9ca31a8372d0c353"`
- `store_id` (`secrets-store-delete-by-id.path.store_id`; string, required) — Store identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `force` (`secrets-store-delete-by-id.query.force`; boolean, optional) — When true, cascade-deletes all secrets in the store before deleting the store itself. Required when deleting a non-empty store. Without this parameter, attempting to delete a non-empty store returns 409.
  - default: `false`

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/secrets_store/stores/$STORE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const store = await client.secretsStore.stores.delete('023e105f4ecef8ad9ca31a8372d0c353', {
  account_id: '985e105f4ecef8ad9ca31a8372d0c353',
});

console.log(store);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
store = client.secrets_store.stores.delete(
    store_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="985e105f4ecef8ad9ca31a8372d0c353",
)
print(store)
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
  store, err := client.SecretsStore.Stores.Delete(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    secrets_store.StoreDeleteParams{
      AccountID: cloudflare.F("985e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", store)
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

Store deleted.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {}
}
```

- `errors` (`secrets-store-delete-by-id.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`secrets-store-delete-by-id.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`secrets-store-delete-by-id.response.200.errors.message`; string, required)
  - `documentation_url` (`secrets-store-delete-by-id.response.200.errors.documentation_url`; string, optional)
  - `source` (`secrets-store-delete-by-id.response.200.errors.source`; object, optional)
    - `pointer` (`secrets-store-delete-by-id.response.200.errors.source.pointer`; string, optional)
- `messages` (`secrets-store-delete-by-id.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`secrets-store-delete-by-id.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`secrets-store-delete-by-id.response.200.messages.message`; string, required)
  - `documentation_url` (`secrets-store-delete-by-id.response.200.messages.documentation_url`; string, optional)
  - `source` (`secrets-store-delete-by-id.response.200.messages.source`; object, optional)
    - `pointer` (`secrets-store-delete-by-id.response.200.messages.source.pointer`; string, optional)
- `success` (`secrets-store-delete-by-id.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`secrets-store-delete-by-id.response.200.result`; object, optional, nullable) — Result is null for delete operations.

### 409

Store is not empty. Use force=true to cascade-delete all secrets.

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

- `errors` (`secrets-store-delete-by-id.response.409.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`secrets-store-delete-by-id.response.409.messages`; array of object, required)
  - example: `[]`
- `result` (`secrets-store-delete-by-id.response.409.result`; object, required, nullable)
  - one of `null`
- `success` (`secrets-store-delete-by-id.response.409.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 4XX

Delete store failure.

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

- `errors` (`secrets-store-delete-by-id.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`secrets-store-delete-by-id.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`secrets-store-delete-by-id.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`secrets-store-delete-by-id.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/secrets-store/stores/methods/delete/index.md
