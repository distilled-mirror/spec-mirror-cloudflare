---
title: "Get a token"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a token

Path: API Reference › AI Search › Tokens

`GET /accounts/{account_id}/ai-search/tokens/{id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-search/tokens/{id}`

Retrieve a stored AI Search credential without exposing its secret.

Accepted token permissions (at least one required): `AI Search Metadata Read`, `AI Search Write`, `AI Search Read`, `Auto Rag Write`, `Auto Rag Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`ai-search-fetch-tokens.path.account_id`; string, required)
  - example: `"c3dc5f0b34a14ff8e1b3ec04895e1b22"`
- `id` (`ai-search-fetch-tokens.path.id`; string, required)
  - format: `uuid` · example: `"62af0db3-c410-40b2-9ee3-0e93f6dd1de0"`

## Code samples

### cf CLI

```cf
cf ai-search tokens get <token-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-search/tokens/$ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.aiSearch.tokens.read('62af0db3-c410-40b2-9ee3-0e93f6dd1de0', {
  account_id: 'c3dc5f0b34a14ff8e1b3ec04895e1b22',
});

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.aisearch.tokens.read(
    id="62af0db3-c410-40b2-9ee3-0e93f6dd1de0",
    account_id="c3dc5f0b34a14ff8e1b3ec04895e1b22",
)
print(response.id)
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
  response, err := client.AISearch.Tokens.Read(
    context.TODO(),
    "62af0db3-c410-40b2-9ee3-0e93f6dd1de0",
    ai_search.TokenReadParams{
      AccountID: cloudflare.F("c3dc5f0b34a14ff8e1b3ec04895e1b22"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ID)
}

```

### Terraform

```terraform
# No HCL example is available for cloudflare_ai_search_token.

# Import an existing cloudflare_ai_search_token:
# terraform import cloudflare_ai_search_token.example '<account_id>/<id>'

# No HCL example is available for cloudflare_ai_search_token.
```

## Responses

### 200

Token details.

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

- `result` (`ai-search-fetch-tokens.response.200.result`; object, required)
  - `cf_api_id` (`ai-search-fetch-tokens.response.200.result.cf_api_id`; string, required)
  - `created_at` (`ai-search-fetch-tokens.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `id` (`ai-search-fetch-tokens.response.200.result.id`; string, required)
    - format: `uuid`
  - `modified_at` (`ai-search-fetch-tokens.response.200.result.modified_at`; string, required)
    - format: `date-time`
  - `name` (`ai-search-fetch-tokens.response.200.result.name`; string, required)
  - `created_by` (`ai-search-fetch-tokens.response.200.result.created_by`; string, optional, nullable)
  - `enabled` (`ai-search-fetch-tokens.response.200.result.enabled`; boolean, optional)
    - default: `true`
  - `legacy` (`ai-search-fetch-tokens.response.200.result.legacy`; boolean, optional)
    - default: `true`
  - `modified_by` (`ai-search-fetch-tokens.response.200.result.modified_by`; string, optional, nullable)
- `success` (`ai-search-fetch-tokens.response.200.success`; boolean, required)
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

- `errors` (`ai-search-fetch-tokens.response.400.errors`; array of object, required)
  - `code` (`ai-search-fetch-tokens.response.400.errors.code`; number, required)
  - `message` (`ai-search-fetch-tokens.response.400.errors.message`; string, required)
  - `path` (`ai-search-fetch-tokens.response.400.errors.path`; array of string, required)
- `success` (`ai-search-fetch-tokens.response.400.success`; boolean, required)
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

- `errors` (`ai-search-fetch-tokens.response.404.errors`; array of object, required)
  - `code` (`ai-search-fetch-tokens.response.404.errors.code`; number, required)
  - `message` (`ai-search-fetch-tokens.response.404.errors.message`; string, required)
- `success` (`ai-search-fetch-tokens.response.404.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-search/tokens/methods/get/index.md
