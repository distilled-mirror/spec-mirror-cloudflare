---
title: "Delete a custom provider"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a custom provider

Path: API Reference › AI Gateway › Custom Providers

`DELETE /accounts/{account_id}/ai-gateway/custom-providers/{id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/custom-providers/{id}`

Deletes a custom provider and every pricing rule that belongs to it.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `AI Gateway Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-config-delete-account-provider.path.account_id`; string, required)
  - example: `"3ebbcb006d4d46d7bb6a8c7f14676cb0"`
- `id` (`aig-config-delete-account-provider.path.id`; string, required)
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf ai-gateway custom-providers delete <id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/custom-providers/$ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const customProvider = await client.aiGateway.customProviders.delete(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: '3ebbcb006d4d46d7bb6a8c7f14676cb0' },
);

console.log(customProvider.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
custom_provider = client.ai_gateway.custom_providers.delete(
    id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="3ebbcb006d4d46d7bb6a8c7f14676cb0",
)
print(custom_provider.id)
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
  customProvider, err := client.AIGateway.CustomProviders.Delete(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    ai_gateway.CustomProviderDeleteParams{
      AccountID: cloudflare.F("3ebbcb006d4d46d7bb6a8c7f14676cb0"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", customProvider.ID)
}

```

## Responses

### 200

Returns the Object if it was successfully deleted

#### Example

```json
{
  "result": {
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
  },
  "success": true
}
```

- `result` (`aig-config-delete-account-provider.response.200.result`; object, required)
  - `base_url` (`aig-config-delete-account-provider.response.200.result.base_url`; string, required)
    - format: `uri`
  - `created_at` (`aig-config-delete-account-provider.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `id` (`aig-config-delete-account-provider.response.200.result.id`; string, required)
    - format: `uuid`
  - `modified_at` (`aig-config-delete-account-provider.response.200.result.modified_at`; string, required)
    - format: `date-time`
  - `name` (`aig-config-delete-account-provider.response.200.result.name`; string, required)
  - `slug` (`aig-config-delete-account-provider.response.200.result.slug`; string, required)
    - pattern: `^[a-zA-Z0-9_-]+$`
  - `beta` (`aig-config-delete-account-provider.response.200.result.beta`; boolean, optional)
  - `curl_example` (`aig-config-delete-account-provider.response.200.result.curl_example`; string, optional)
  - `description` (`aig-config-delete-account-provider.response.200.result.description`; string, optional)
  - `enable` (`aig-config-delete-account-provider.response.200.result.enable`; boolean, optional)
  - `headers` (`aig-config-delete-account-provider.response.200.result.headers`; string, optional) — JSON object of extra HTTP headers that AI Gateway sends to the provider. Values can contain credentials.
    - maxLength: `8192`
  - `js_example` (`aig-config-delete-account-provider.response.200.result.js_example`; string, optional)
  - `link` (`aig-config-delete-account-provider.response.200.result.link`; string, optional)
  - `logo` (`aig-config-delete-account-provider.response.200.result.logo`; string, optional)
  - `position` (`aig-config-delete-account-provider.response.200.result.position`; integer, optional)
- `success` (`aig-config-delete-account-provider.response.200.success`; boolean, required)

### 404

Not Found

#### Example

```json
{
  "errors": [
    {
      "code": 7002,
      "message": "Not Found"
    }
  ],
  "success": true
}
```

- `errors` (`aig-config-delete-account-provider.response.404.errors`; array of object, required)
  - `code` (`aig-config-delete-account-provider.response.404.errors.code`; number, required)
    - example: `7002`
  - `message` (`aig-config-delete-account-provider.response.404.errors.message`; string, required)
    - example: `"Not Found"`
- `success` (`aig-config-delete-account-provider.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/custom-providers/methods/delete/index.md
