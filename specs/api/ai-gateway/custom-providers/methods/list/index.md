---
title: "List custom providers"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List custom providers

Path: API Reference › AI Gateway › Custom Providers

`GET /accounts/{account_id}/ai-gateway/custom-providers`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/custom-providers`

Lists the custom providers configured for the account, ordered by position and then name.

Accepted token permissions (at least one required): `AI Gateway Write`, `AI Gateway Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-config-list-account-provider.path.account_id`; string, required)
  - example: `"3ebbcb006d4d46d7bb6a8c7f14676cb0"`

## Query parameters

- `page` (`aig-config-list-account-provider.query.page`; integer, optional)
  - maximum: `9007199254740991` · minimum: `1` · default: `1`
- `per_page` (`aig-config-list-account-provider.query.per_page`; integer, optional)
  - maximum: `100` · minimum: `1` · default: `20`
- `beta` (`aig-config-list-account-provider.query.beta`; boolean, optional)
- `enable` (`aig-config-list-account-provider.query.enable`; boolean, optional)
- `search` (`aig-config-list-account-provider.query.search`; string, optional) — Search by id, name, slug

## Code samples

### cf CLI

```cf
cf ai-gateway custom-providers list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/custom-providers \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const customProviderListResponse of client.aiGateway.customProviders.list({
  account_id: '3ebbcb006d4d46d7bb6a8c7f14676cb0',
})) {
  console.log(customProviderListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.ai_gateway.custom_providers.list(
    account_id="3ebbcb006d4d46d7bb6a8c7f14676cb0",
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
  "github.com/cloudflare/cloudflare-go/ai_gateway"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.AIGateway.CustomProviders.List(context.TODO(), ai_gateway.CustomProviderListParams{
    AccountID: cloudflare.F("3ebbcb006d4d46d7bb6a8c7f14676cb0"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List objects

#### Example

```json
{
  "result": [
    {
      "base_url": "http://example.com",
      "beta": true,
      "created_at": "2019-08-24T14:15:22Z",
      "curl_example": "string",
      "description": "string",
      "enable": true,
      "headers": "string",
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "js_example": "string",
      "link": "string",
      "logo": "string",
      "modified_at": "2019-08-24T14:15:22Z",
      "name": "string",
      "position": 0,
      "slug": "string"
    }
  ],
  "success": true
}
```

- `result` (`aig-config-list-account-provider.response.200.result`; array of object, required)
  - `base_url` (`aig-config-list-account-provider.response.200.result.base_url`; string, required)
    - format: `uri`
  - `created_at` (`aig-config-list-account-provider.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `id` (`aig-config-list-account-provider.response.200.result.id`; string, required)
    - format: `uuid`
  - `modified_at` (`aig-config-list-account-provider.response.200.result.modified_at`; string, required)
    - format: `date-time`
  - `name` (`aig-config-list-account-provider.response.200.result.name`; string, required)
  - `slug` (`aig-config-list-account-provider.response.200.result.slug`; string, required)
    - pattern: `^[a-zA-Z0-9_-]+$`
  - `beta` (`aig-config-list-account-provider.response.200.result.beta`; boolean, optional)
  - `curl_example` (`aig-config-list-account-provider.response.200.result.curl_example`; string, optional)
  - `description` (`aig-config-list-account-provider.response.200.result.description`; string, optional)
  - `enable` (`aig-config-list-account-provider.response.200.result.enable`; boolean, optional)
  - `headers` (`aig-config-list-account-provider.response.200.result.headers`; string, optional) — JSON object of extra HTTP headers that AI Gateway sends to the provider. Values can contain credentials.
    - maxLength: `8192`
  - `js_example` (`aig-config-list-account-provider.response.200.result.js_example`; string, optional)
  - `link` (`aig-config-list-account-provider.response.200.result.link`; string, optional)
  - `logo` (`aig-config-list-account-provider.response.200.result.logo`; string, optional)
  - `position` (`aig-config-list-account-provider.response.200.result.position`; integer, optional)
- `success` (`aig-config-list-account-provider.response.200.success`; boolean, required)

### 400

Bad Request

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`aig-config-list-account-provider.response.400.errors`; array of object, required)
  - `message` (`aig-config-list-account-provider.response.400.errors.message`; string, required)
- `result` (`aig-config-list-account-provider.response.400.result`; object, required)
- `success` (`aig-config-list-account-provider.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/custom-providers/methods/list/index.md
