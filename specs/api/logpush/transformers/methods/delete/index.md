---
title: "Delete transformer"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete transformer

Path: API Reference › Logpush › Transformers

`DELETE /accounts/{account_id}/logpush/transformers/{transformer_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/logpush/transformers/{transformer_id}`

Deletes a custom log transformer. Returns 409 Conflict if any active logpush jobs reference the transformer.

Accepted token permissions (at least one required): `Logs Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`delete-accounts-account_id-logpush-transformers-transformer_id.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `transformer_id` (`delete-accounts-account_id-logpush-transformers-transformer_id.path.transformer_id`; integer, required) — The transformer ID.
  - minimum: `1` · example: `42`

## Code samples

### cf CLI

```cf
cf logpush transformers delete <transformer-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/logpush/transformers/$TRANSFORMER_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const transformer = await client.logpush.transformers.delete(42, {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(transformer.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
transformer = client.logpush.transformers.delete(
    transformer_id=42,
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(transformer.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/logpush"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  transformer, err := client.Logpush.Transformers.Delete(
    context.TODO(),
    int64(42),
    logpush.TransformerDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", transformer.ID)
}

```

## Responses

### 200

Delete transformer response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": 42
  }
}
```

- `errors` (`delete-accounts-account_id-logpush-transformers-transformer_id.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`delete-accounts-account_id-logpush-transformers-transformer_id.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`delete-accounts-account_id-logpush-transformers-transformer_id.response.200.errors.message`; string, required)
  - `documentation_url` (`delete-accounts-account_id-logpush-transformers-transformer_id.response.200.errors.documentation_url`; string, optional)
  - `source` (`delete-accounts-account_id-logpush-transformers-transformer_id.response.200.errors.source`; object, optional)
    - `pointer` (`delete-accounts-account_id-logpush-transformers-transformer_id.response.200.errors.source.pointer`; string, optional)
- `messages` (`delete-accounts-account_id-logpush-transformers-transformer_id.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`delete-accounts-account_id-logpush-transformers-transformer_id.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`delete-accounts-account_id-logpush-transformers-transformer_id.response.200.messages.message`; string, required)
  - `documentation_url` (`delete-accounts-account_id-logpush-transformers-transformer_id.response.200.messages.documentation_url`; string, optional)
  - `source` (`delete-accounts-account_id-logpush-transformers-transformer_id.response.200.messages.source`; object, optional)
    - `pointer` (`delete-accounts-account_id-logpush-transformers-transformer_id.response.200.messages.source.pointer`; string, optional)
- `success` (`delete-accounts-account_id-logpush-transformers-transformer_id.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`delete-accounts-account_id-logpush-transformers-transformer_id.response.200.result`; object, optional)
  - `id` (`delete-accounts-account_id-logpush-transformers-transformer_id.response.200.result.id`; integer, optional) — The deleted transformer's ID.
    - example: `42`

### 409

Conflict — transformer is referenced by active logpush jobs.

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

- `errors` (`delete-accounts-account_id-logpush-transformers-transformer_id.response.409.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`delete-accounts-account_id-logpush-transformers-transformer_id.response.409.messages`; array of object, required)
  - example: `[]`
- `result` (`delete-accounts-account_id-logpush-transformers-transformer_id.response.409.result`; object, required, nullable)
  - one of `null`
- `success` (`delete-accounts-account_id-logpush-transformers-transformer_id.response.409.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 4XX

Delete transformer response failure.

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

- `errors` (`delete-accounts-account_id-logpush-transformers-transformer_id.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`delete-accounts-account_id-logpush-transformers-transformer_id.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`delete-accounts-account_id-logpush-transformers-transformer_id.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`delete-accounts-account_id-logpush-transformers-transformer_id.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/logpush/transformers/methods/delete/index.md
