---
title: "List tokens"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List tokens

Path: API Reference › AI Search › Tokens

`GET /accounts/{account_id}/ai-search/tokens`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-search/tokens`

Lists stored AI Search credentials in the account without exposing their secrets.

Accepted token permissions (at least one required): `AI Search Metadata Read`, `AI Search Write`, `AI Search Read`, `Auto Rag Write`, `Auto Rag Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`ai-search-list-tokens.path.account_id`; string, required)
  - example: `"c3dc5f0b34a14ff8e1b3ec04895e1b22"`

## Query parameters

- `page` (`ai-search-list-tokens.query.page`; integer, optional) — Page number (1-indexed).
  - maximum: `100` · minimum: `1` · default: `1` · example: `1`
- `per_page` (`ai-search-list-tokens.query.per_page`; integer, optional) — Number of results per page.
  - maximum: `100` · minimum: `1` · default: `20` · example: `20`
- `search` (`ai-search-list-tokens.query.search`; string, optional) — Filter tokens whose name contains this string (case-insensitive).
  - maxLength: `256` · example: `"my-token"`

## Code samples

### cf CLI

```cf
cf ai-search tokens list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-search/tokens \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const tokenListResponse of client.aiSearch.tokens.list({
  account_id: 'c3dc5f0b34a14ff8e1b3ec04895e1b22',
})) {
  console.log(tokenListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.aisearch.tokens.list(
    account_id="c3dc5f0b34a14ff8e1b3ec04895e1b22",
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
  "github.com/cloudflare/cloudflare-go/ai_search"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.AISearch.Tokens.List(context.TODO(), ai_search.TokenListParams{
    AccountID: cloudflare.F("c3dc5f0b34a14ff8e1b3ec04895e1b22"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
# No HCL example is available for cloudflare_ai_search_token.

# No HCL example is available for cloudflare_ai_search_tokens.
```

## Responses

### 200

List of tokens.

#### Example

```json
{
  "result": [
    {
      "cf_api_id": "string",
      "created_at": "2019-08-24T14:15:22Z",
      "created_by": "string",
      "enabled": true,
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "legacy": true,
      "modified_at": "2019-08-24T14:15:22Z",
      "modified_by": "string",
      "name": "string"
    }
  ],
  "result_info": {
    "count": 0,
    "page": 0,
    "per_page": 0,
    "total_count": 0
  },
  "success": true
}
```

- `result` (`ai-search-list-tokens.response.200.result`; array of object, required)
  - `cf_api_id` (`ai-search-list-tokens.response.200.result.cf_api_id`; string, required)
  - `created_at` (`ai-search-list-tokens.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `id` (`ai-search-list-tokens.response.200.result.id`; string, required)
    - format: `uuid`
  - `modified_at` (`ai-search-list-tokens.response.200.result.modified_at`; string, required)
    - format: `date-time`
  - `name` (`ai-search-list-tokens.response.200.result.name`; string, required)
  - `created_by` (`ai-search-list-tokens.response.200.result.created_by`; string, optional, nullable)
  - `enabled` (`ai-search-list-tokens.response.200.result.enabled`; boolean, optional)
    - default: `true`
  - `legacy` (`ai-search-list-tokens.response.200.result.legacy`; boolean, optional)
    - default: `true`
  - `modified_by` (`ai-search-list-tokens.response.200.result.modified_by`; string, optional, nullable)
- `result_info` (`ai-search-list-tokens.response.200.result_info`; object, required)
  - `count` (`ai-search-list-tokens.response.200.result_info.count`; number, required)
  - `page` (`ai-search-list-tokens.response.200.result_info.page`; number, required)
  - `per_page` (`ai-search-list-tokens.response.200.result_info.per_page`; number, required)
  - `total_count` (`ai-search-list-tokens.response.200.result_info.total_count`; number, required)
- `success` (`ai-search-list-tokens.response.200.success`; boolean, required)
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

- `errors` (`ai-search-list-tokens.response.400.errors`; array of object, required)
  - `code` (`ai-search-list-tokens.response.400.errors.code`; number, required)
  - `message` (`ai-search-list-tokens.response.400.errors.message`; string, required)
  - `path` (`ai-search-list-tokens.response.400.errors.path`; array of string, required)
- `success` (`ai-search-list-tokens.response.400.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-search/tokens/methods/list/index.md
