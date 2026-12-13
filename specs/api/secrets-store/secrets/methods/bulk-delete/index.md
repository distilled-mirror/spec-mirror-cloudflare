---
title: "Delete secrets"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete secrets

Path: API Reference › Secrets Store › Secrets

`DELETE /accounts/{account_id}/secrets_store/stores/{store_id}/secrets`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/secrets_store/stores/{store_id}/secrets`

Deletes one or more secrets.

Accepted token permissions (at least one required): `Secrets Store Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`secrets-store-delete-bulk.path.account_id`; string, required) — Account identifier.
  - maxLength: `32` · example: `"985e105f4ecef8ad9ca31a8372d0c353"`
- `store_id` (`secrets-store-delete-bulk.path.store_id`; string, required) — Store identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `ids` (`secrets-store-delete-bulk.ids`; array of string, required) — List of secret identifier tags to delete.
  - maxLength: `32` · example: `["3fd85f74b32742f1bff64a85009dda07"]`

## Example request

```json
{
  "ids": [
    "3fd85f74b32742f1bff64a85009dda07"
  ]
}
```

## Code samples

### cf CLI

```cf
cf secrets-store secrets bulk-delete \
    --store-id <store-id> \
    --ids <ids>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/secrets_store/stores/$STORE_ID/secrets \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"ids":["3fd85f74b32742f1bff64a85009dda07"]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const response = await client.secretsStore.stores.secrets.bulkDelete(
  '023e105f4ecef8ad9ca31a8372d0c353',
  { account_id: '985e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(response);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
response = client.secrets_store.stores.secrets.bulk_delete(
    store_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="985e105f4ecef8ad9ca31a8372d0c353",
)
print(response)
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
  response, err := client.SecretsStore.Stores.Secrets.BulkDelete(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    secrets_store.StoreSecretBulkDeleteParams{
      AccountID: cloudflare.F("985e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response)
}

```

## Responses

### 202

Secrets deletion accepted.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {}
}
```

- `errors` (`secrets-store-delete-bulk.response.202.errors`; array of object, required)
  - example: `[]`
  - `code` (`secrets-store-delete-bulk.response.202.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`secrets-store-delete-bulk.response.202.errors.message`; string, required)
  - `documentation_url` (`secrets-store-delete-bulk.response.202.errors.documentation_url`; string, optional)
  - `source` (`secrets-store-delete-bulk.response.202.errors.source`; object, optional)
    - `pointer` (`secrets-store-delete-bulk.response.202.errors.source.pointer`; string, optional)
- `messages` (`secrets-store-delete-bulk.response.202.messages`; array of object, required)
  - example: `[]`
  - `code` (`secrets-store-delete-bulk.response.202.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`secrets-store-delete-bulk.response.202.messages.message`; string, required)
  - `documentation_url` (`secrets-store-delete-bulk.response.202.messages.documentation_url`; string, optional)
  - `source` (`secrets-store-delete-bulk.response.202.messages.source`; object, optional)
    - `pointer` (`secrets-store-delete-bulk.response.202.messages.source.pointer`; string, optional)
- `success` (`secrets-store-delete-bulk.response.202.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`secrets-store-delete-bulk.response.202.result`; object, optional, nullable) — Result is null for delete operations.

### 4XX

Delete secrets response failure.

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

- `errors` (`secrets-store-delete-bulk.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`secrets-store-delete-bulk.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`secrets-store-delete-bulk.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`secrets-store-delete-bulk.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/secrets-store/secrets/methods/bulk-delete/index.md
