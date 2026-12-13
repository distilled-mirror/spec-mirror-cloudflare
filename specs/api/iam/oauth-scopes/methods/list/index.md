---
title: "List OAuth Scopes"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List OAuth Scopes

Path: API Reference › IAM › Oauth Scopes

`GET /oauth/scopes`

URL: `https://api.cloudflare.com/client/v4/oauth/scopes`

List all available OAuth scopes. This endpoint requires authentication but has no authorization role requirements.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Code samples

### cf CLI

```cf
cf iam oauth-scopes list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/oauth/scopes \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const oauthScopeListResponse of client.iam.oauthScopes.list()) {
  console.log(oauthScopeListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.iam.oauth_scopes.list()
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
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.IAM.OAuthScopes.List(context.TODO())
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_oauth_scopes" "example_oauth_scopes" {

}
```

## Responses

### 200

List OAuth Scopes response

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
    "total_count": 2000
  },
  "result": [
    {
      "category": "account_and_billing",
      "id": "account.read",
      "name": "Account Read",
      "scopes": [
        "com.cloudflare.api.account"
      ]
    }
  ]
}
```

- `errors` (`oauth-scopes-list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`oauth-scopes-list.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`oauth-scopes-list.response.200.errors.message`; string, required)
  - `documentation_url` (`oauth-scopes-list.response.200.errors.documentation_url`; string, optional)
  - `source` (`oauth-scopes-list.response.200.errors.source`; object, optional)
    - `pointer` (`oauth-scopes-list.response.200.errors.source.pointer`; string, optional)
- `messages` (`oauth-scopes-list.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`oauth-scopes-list.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`oauth-scopes-list.response.200.messages.message`; string, required)
  - `documentation_url` (`oauth-scopes-list.response.200.messages.documentation_url`; string, optional)
  - `source` (`oauth-scopes-list.response.200.messages.source`; object, optional)
    - `pointer` (`oauth-scopes-list.response.200.messages.source.pointer`; string, optional)
- `success` (`oauth-scopes-list.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`oauth-scopes-list.response.200.result_info`; object, optional)
  - `count` (`oauth-scopes-list.response.200.result_info.count`; number, optional) — Total number of results for the requested service
    - example: `1`
  - `page` (`oauth-scopes-list.response.200.result_info.page`; number, optional) — Current page within paginated list of results
    - example: `1`
  - `per_page` (`oauth-scopes-list.response.200.result_info.per_page`; number, optional) — Number of results per page of results
    - example: `20`
  - `total_count` (`oauth-scopes-list.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters
    - example: `2000`
- `result` (`oauth-scopes-list.response.200.result`; array of object, optional)
  - `id` (`oauth-scopes-list.response.200.result.id`; string, required) — The scope label to use in the scopes array when creating or updating an OAuth client.
    - example: `"account.read"`
  - `name` (`oauth-scopes-list.response.200.result.name`; string, required) — Human-readable name of the OAuth scope.
    - example: `"Account Read"`
  - `category` (`oauth-scopes-list.response.200.result.category`; string, optional) — Category for grouping scopes in the UI.
    - example: `"account_and_billing"`
  - `scopes` (`oauth-scopes-list.response.200.result.scopes`; array of string, optional) — The underlying resource scopes (Bach scopes) that define which resources this OAuth scope can act upon.
    - example: `["com.cloudflare.api.account"]`

### 4XX

List OAuth Scopes response failure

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

- `errors` (`oauth-scopes-list.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`oauth-scopes-list.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`oauth-scopes-list.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`oauth-scopes-list.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/iam/oauth-scopes/methods/list/index.md
