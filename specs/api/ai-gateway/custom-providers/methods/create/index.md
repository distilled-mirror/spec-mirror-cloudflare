---
title: "Create a custom provider"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a custom provider

Path: API Reference › AI Gateway › Custom Providers

`POST /accounts/{account_id}/ai-gateway/custom-providers`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/custom-providers`

Creates an account-level custom provider that forwards AI Gateway requests to the HTTPS base URL you supply. Requests reference the provider as `custom-{slug}`, so the slug must be unique within the account.

Accepted token permissions (at least one required): `AI Gateway Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-config-create-account-provider.path.account_id`; string, required)
  - example: `"3ebbcb006d4d46d7bb6a8c7f14676cb0"`

## Request body

- `base_url` (`aig-config-create-account-provider.base_url`; string, required)
  - format: `uri`
- `name` (`aig-config-create-account-provider.name`; string, required)
- `slug` (`aig-config-create-account-provider.slug`; string, required)
  - pattern: `^[a-zA-Z0-9_-]+$`
- `beta` (`aig-config-create-account-provider.beta`; boolean, optional)
- `curl_example` (`aig-config-create-account-provider.curl_example`; string, optional)
- `description` (`aig-config-create-account-provider.description`; string, optional)
- `enable` (`aig-config-create-account-provider.enable`; boolean, optional)
- `headers` (`aig-config-create-account-provider.headers`; string, optional) — JSON object of extra HTTP headers that AI Gateway sends to the provider. Values can contain credentials.
  - maxLength: `8192`
- `js_example` (`aig-config-create-account-provider.js_example`; string, optional)
- `link` (`aig-config-create-account-provider.link`; string, optional)
- `position` (`aig-config-create-account-provider.position`; integer, optional)

## Example request

```json
{
  "base_url": "http://example.com",
  "beta": true,
  "curl_example": "string",
  "description": "string",
  "enable": true,
  "headers": "string",
  "js_example": "string",
  "link": "string",
  "name": "string",
  "position": 0,
  "slug": "string"
}
```

## Code samples

### cf CLI

```cf
cf ai-gateway custom-providers create \
    --base-url <base-url> \
    --name <name> \
    --slug <slug>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/custom-providers \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"base_url":"<base_url>","name":"<name>","slug":"<slug>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const customProvider = await client.aiGateway.customProviders.create({
  account_id: '3ebbcb006d4d46d7bb6a8c7f14676cb0',
  base_url: 'https://example.com',
  name: 'name',
  slug: 'slug',
});

console.log(customProvider.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
custom_provider = client.ai_gateway.custom_providers.create(
    account_id="3ebbcb006d4d46d7bb6a8c7f14676cb0",
    base_url="https://example.com",
    name="name",
    slug="slug",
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
  customProvider, err := client.AIGateway.CustomProviders.New(context.TODO(), ai_gateway.CustomProviderNewParams{
    AccountID: cloudflare.F("3ebbcb006d4d46d7bb6a8c7f14676cb0"),
    BaseURL: cloudflare.F("https://example.com"),
    Name: cloudflare.F("name"),
    Slug: cloudflare.F("slug"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", customProvider.ID)
}

```

## Responses

### 200

Returns the created Object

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

- `result` (`aig-config-create-account-provider.response.200.result`; object, required)
  - `base_url` (`aig-config-create-account-provider.response.200.result.base_url`; string, required)
    - format: `uri`
  - `created_at` (`aig-config-create-account-provider.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `id` (`aig-config-create-account-provider.response.200.result.id`; string, required)
    - format: `uuid`
  - `modified_at` (`aig-config-create-account-provider.response.200.result.modified_at`; string, required)
    - format: `date-time`
  - `name` (`aig-config-create-account-provider.response.200.result.name`; string, required)
  - `slug` (`aig-config-create-account-provider.response.200.result.slug`; string, required)
    - pattern: `^[a-zA-Z0-9_-]+$`
  - `beta` (`aig-config-create-account-provider.response.200.result.beta`; boolean, optional)
  - `curl_example` (`aig-config-create-account-provider.response.200.result.curl_example`; string, optional)
  - `description` (`aig-config-create-account-provider.response.200.result.description`; string, optional)
  - `enable` (`aig-config-create-account-provider.response.200.result.enable`; boolean, optional)
  - `headers` (`aig-config-create-account-provider.response.200.result.headers`; string, optional) — JSON object of extra HTTP headers that AI Gateway sends to the provider. Values can contain credentials.
    - maxLength: `8192`
  - `js_example` (`aig-config-create-account-provider.response.200.result.js_example`; string, optional)
  - `link` (`aig-config-create-account-provider.response.200.result.link`; string, optional)
  - `logo` (`aig-config-create-account-provider.response.200.result.logo`; string, optional)
  - `position` (`aig-config-create-account-provider.response.200.result.position`; integer, optional)
- `success` (`aig-config-create-account-provider.response.200.success`; boolean, required)

### 400

Input Validation Error

#### Example

```json
{
  "errors": [
    {
      "code": 7001,
      "message": "Input Validation Error",
      "path": [
        "body"
      ]
    }
  ],
  "success": true
}
```

- `errors` (`aig-config-create-account-provider.response.400.errors`; array of object, required)
  - `code` (`aig-config-create-account-provider.response.400.errors.code`; number, required)
    - example: `7001`
  - `message` (`aig-config-create-account-provider.response.400.errors.message`; string, required)
    - example: `"Input Validation Error"`
  - `path` (`aig-config-create-account-provider.response.400.errors.path`; array of string, required)
- `success` (`aig-config-create-account-provider.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/custom-providers/methods/create/index.md
