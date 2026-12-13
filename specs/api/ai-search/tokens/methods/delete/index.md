---
title: "Delete a token"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a token

Path: API Reference › AI Search › Tokens

`DELETE /accounts/{account_id}/ai-search/tokens/{id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-search/tokens/{id}`

Deletes a stored AI Search credential permanently. Credentials in use by an instance cannot be deleted.

Accepted token permissions (at least one required): `AI Search Write`, `Auto Rag Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`ai-search-delete-tokens.path.account_id`; string, required)
  - example: `"c3dc5f0b34a14ff8e1b3ec04895e1b22"`
- `id` (`ai-search-delete-tokens.path.id`; string, required)
  - format: `uuid` · example: `"62af0db3-c410-40b2-9ee3-0e93f6dd1de0"`

## Code samples

### cf CLI

```cf
cf ai-search tokens delete <token-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-search/tokens/$ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const token = await client.aiSearch.tokens.delete('62af0db3-c410-40b2-9ee3-0e93f6dd1de0', {
  account_id: 'c3dc5f0b34a14ff8e1b3ec04895e1b22',
});

console.log(token);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
token = client.aisearch.tokens.delete(
    id="62af0db3-c410-40b2-9ee3-0e93f6dd1de0",
    account_id="c3dc5f0b34a14ff8e1b3ec04895e1b22",
)
print(token)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/ai_search"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  token, err := client.AISearch.Tokens.Delete(
    context.TODO(),
    "62af0db3-c410-40b2-9ee3-0e93f6dd1de0",
    ai_search.TokenDeleteParams{
      AccountID: cloudflare.F("c3dc5f0b34a14ff8e1b3ec04895e1b22"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", token)
}

```

### Terraform

```terraform
# No HCL example is available for cloudflare_ai_search_token.

# Import an existing cloudflare_ai_search_token:
# terraform import cloudflare_ai_search_token.example '<account_id>/<id>'
```

## Responses

### 200

Token deleted.

#### Example

```json
{
  "result": {},
  "success": true
}
```

- `result` (`ai-search-delete-tokens.response.200.result`; object, required)
- `success` (`ai-search-delete-tokens.response.200.success`; boolean, required)
  - one of `true`

### 400

Input Validation Error.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string",
      "path": [
        "string"
      ]
    }
  ],
  "success": false
}
```

- `errors` (`ai-search-delete-tokens.response.400.errors`; array of object, required)
  - `code` (`ai-search-delete-tokens.response.400.errors.code`; number, required)
  - `message` (`ai-search-delete-tokens.response.400.errors.message`; string, required)
  - `path` (`ai-search-delete-tokens.response.400.errors.path`; array of string, required)
- `success` (`ai-search-delete-tokens.response.400.success`; boolean, required)
  - one of `false`

### 404

Token not found.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`ai-search-delete-tokens.response.404.errors`; array of object, required)
  - `code` (`ai-search-delete-tokens.response.404.errors.code`; number, required)
  - `message` (`ai-search-delete-tokens.response.404.errors.message`; string, required)
- `success` (`ai-search-delete-tokens.response.404.success`; boolean, required)
  - one of `false`

### 409

Token in use by instances.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`ai-search-delete-tokens.response.409.errors`; array of object, required)
  - `code` (`ai-search-delete-tokens.response.409.errors.code`; number, required)
  - `message` (`ai-search-delete-tokens.response.409.errors.message`; string, required)
- `success` (`ai-search-delete-tokens.response.409.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-search/tokens/methods/delete/index.md
