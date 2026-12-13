---
title: "Create a token"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a token

Path: API Reference › AI Search › Tokens

`POST /accounts/{account_id}/ai-search/tokens`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-search/tokens`

Create a stored Cloudflare credential for an AI Search instance to access its data source.

Accepted token permissions (at least one required): `AI Search Write`, `Auto Rag Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`ai-search-create-tokens.path.account_id`; string, required)
  - example: `"c3dc5f0b34a14ff8e1b3ec04895e1b22"`

## Request body

- `cf_api_id` (`ai-search-create-tokens.cf_api_id`; string, required)
  - example: `"a1b2c3d4e5f6"`
- `cf_api_key` (`ai-search-create-tokens.cf_api_key`; string, required)
  - example: `"abc123"`
- `name` (`ai-search-create-tokens.name`; string, required)
  - example: `"my-token"`
- `legacy` (`ai-search-create-tokens.legacy`; boolean, optional)
  - default: `true`

## Example request

```json
{
  "cf_api_id": "a1b2c3d4e5f6",
  "cf_api_key": "abc123",
  "legacy": true,
  "name": "my-token"
}
```

## Code samples

### cf CLI

```cf
cf ai-search tokens create <name> \
    --api-token-id <api-token-id> \
    --api-token <api-token>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-search/tokens \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"cf_api_id":"a1b2c3d4e5f6","cf_api_key":"abc123","name":"my-token"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const token = await client.aiSearch.tokens.create({
  account_id: 'c3dc5f0b34a14ff8e1b3ec04895e1b22',
  cf_api_id: 'a1b2c3d4e5f6',
  cf_api_key: 'abc123',
  name: 'my-token',
});

console.log(token.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
token = client.aisearch.tokens.create(
    account_id="c3dc5f0b34a14ff8e1b3ec04895e1b22",
    cf_api_id="a1b2c3d4e5f6",
    cf_api_key="abc123",
    name="my-token",
)
print(token.id)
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
  token, err := client.AISearch.Tokens.New(context.TODO(), ai_search.TokenNewParams{
    AccountID: cloudflare.F("c3dc5f0b34a14ff8e1b3ec04895e1b22"),
    CfAPIID: cloudflare.F("a1b2c3d4e5f6"),
    CfAPIKey: cloudflare.F("abc123"),
    Name: cloudflare.F("my-token"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", token.ID)
}

```

### Terraform

```terraform
# No HCL example is available for cloudflare_ai_search_token.

# Import an existing cloudflare_ai_search_token:
# terraform import cloudflare_ai_search_token.example '<account_id>/<id>'
```

## Responses

### 201

Token created.

#### Example

```json
{
  "result": {
    "cf_api_id": "string",
    "created_at": "2019-08-24T14:15:22Z",
    "created_by": "string",
    "enabled": true,
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "legacy": true,
    "modified_at": "2019-08-24T14:15:22Z",
    "modified_by": "string",
    "name": "string"
  },
  "success": true
}
```

- `result` (`ai-search-create-tokens.response.201.result`; object, required)
  - `cf_api_id` (`ai-search-create-tokens.response.201.result.cf_api_id`; string, required)
  - `created_at` (`ai-search-create-tokens.response.201.result.created_at`; string, required)
    - format: `date-time`
  - `id` (`ai-search-create-tokens.response.201.result.id`; string, required)
    - format: `uuid`
  - `modified_at` (`ai-search-create-tokens.response.201.result.modified_at`; string, required)
    - format: `date-time`
  - `name` (`ai-search-create-tokens.response.201.result.name`; string, required)
  - `created_by` (`ai-search-create-tokens.response.201.result.created_by`; string, optional, nullable)
  - `enabled` (`ai-search-create-tokens.response.201.result.enabled`; boolean, optional)
    - default: `true`
  - `legacy` (`ai-search-create-tokens.response.201.result.legacy`; boolean, optional)
    - default: `true`
  - `modified_by` (`ai-search-create-tokens.response.201.result.modified_by`; string, optional, nullable)
- `success` (`ai-search-create-tokens.response.201.success`; boolean, required)
  - one of `true`

### 400

Ai search instance invalid token.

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

- `errors` (`ai-search-create-tokens.response.400.errors`; array of object, required)
  - `code` (`ai-search-create-tokens.response.400.errors.code`; number, required)
  - `message` (`ai-search-create-tokens.response.400.errors.message`; string, required)
- `success` (`ai-search-create-tokens.response.400.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-search/tokens/methods/create/index.md
