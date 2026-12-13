---
title: "Create a namespace"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a namespace

Path: API Reference › AI Search › Namespace

`POST /accounts/{account_id}/ai-search/namespaces`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-search/namespaces`

Create a namespace for organizing AI Search instances.

Accepted token permissions (at least one required): `AI Search Write`, `Auto Rag Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`ai-search-create-namespace.path.account_id`; string, required)
  - example: `"c3dc5f0b34a14ff8e1b3ec04895e1b22"`

## Request body

- `name` (`ai-search-create-namespace.name`; string, required)
  - pattern: `^[a-z0-9]([a-z0-9-]{0,26}[a-z0-9])?$`
- `description` (`ai-search-create-namespace.description`; string, optional, nullable) — Optional description for the namespace. Max 256 characters.
  - maxLength: `256` · example: `"Production environment"`
- `public_endpoint_params` (`ai-search-create-namespace.public_endpoint_params`; object, optional)
  - `authorized_hosts` (`ai-search-create-namespace.public_endpoint_params.authorized_hosts`; array of string, optional)
  - `chat_completions_endpoint` (`ai-search-create-namespace.public_endpoint_params.chat_completions_endpoint`; object, optional)
    - `disabled` (`ai-search-create-namespace.public_endpoint_params.chat_completions_endpoint.disabled`; boolean, optional) — Disable chat completions endpoint for this public endpoint.
      - default: `false`
  - `custom_domains` (`ai-search-create-namespace.public_endpoint_params.custom_domains`; array of string, optional, nullable) — Custom domain hostnames that alias this public endpoint. GET and create responses return the current set; on update (PUT) this field is only echoed back when supplied in the request body, otherwise it is null (omit it to leave domains unchanged).
    - maxLength: `253` · minLength: `1`
  - `default_domain_enabled` (`ai-search-create-namespace.public_endpoint_params.default_domain_enabled`; boolean, optional) — When false, the instance is reachable only via a registered custom domain and the default <public_endpoint_id>.search.ai.cloudflare.com host returns 404. Requires at least one custom domain. Defaults to true. public_endpoint_params is replaced wholesale on update, so resend default_domain_enabled on every update to keep the default host off — omitting it resets to true.
    - default: `true`
  - `enabled` (`ai-search-create-namespace.public_endpoint_params.enabled`; boolean, optional)
    - default: `false`
  - `instances_allowed` (`ai-search-create-namespace.public_endpoint_params.instances_allowed`; array of string, optional) — Instance IDs exposed through the namespace public endpoint. Empty means nothing is searchable. Every ID must reference an existing instance in this namespace, and the list must stay within the account's multi-instance search limit.
    - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · default: `[]` · example: `["docs","blog"]`
  - `mcp` (`ai-search-create-namespace.public_endpoint_params.mcp`; object, optional)
    - `description` (`ai-search-create-namespace.public_endpoint_params.mcp.description`; string, optional)
      - default: `"Finds exactly what you're looking for"`
    - `disabled` (`ai-search-create-namespace.public_endpoint_params.mcp.disabled`; boolean, optional) — Disable MCP endpoint for this public endpoint.
      - default: `false`
  - `rate_limit` (`ai-search-create-namespace.public_endpoint_params.rate_limit`; object, optional)
    - `period_ms` (`ai-search-create-namespace.public_endpoint_params.rate_limit.period_ms`; integer, optional)
      - maximum: `3600000` · minimum: `60000`
    - `requests` (`ai-search-create-namespace.public_endpoint_params.rate_limit.requests`; integer, optional)
      - minimum: `1`
    - `technique` (`ai-search-create-namespace.public_endpoint_params.rate_limit.technique`; string, optional)
      - one of `"fixed"`, `"sliding"`
  - `search_endpoint` (`ai-search-create-namespace.public_endpoint_params.search_endpoint`; object, optional)
    - `disabled` (`ai-search-create-namespace.public_endpoint_params.search_endpoint.disabled`; boolean, optional) — Disable search endpoint for this public endpoint.
      - default: `false`

## Example request

```json
{
  "description": "Production environment",
  "name": "string",
  "public_endpoint_params": {
    "authorized_hosts": [
      "string"
    ],
    "chat_completions_endpoint": {
      "disabled": false
    },
    "custom_domains": [
      "search.example.com"
    ],
    "default_domain_enabled": true,
    "enabled": false,
    "instances_allowed": [
      "docs",
      "blog"
    ],
    "mcp": {
      "description": "Finds exactly what you're looking for",
      "disabled": false
    },
    "rate_limit": {
      "period_ms": 60000,
      "requests": 1,
      "technique": "fixed"
    },
    "search_endpoint": {
      "disabled": false
    }
  }
}
```

## Code samples

### cf CLI

```cf
cf ai-search namespace create <namespace>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-search/namespaces \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"<name>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const namespace = await client.aiSearch.namespaces.create({
  account_id: 'c3dc5f0b34a14ff8e1b3ec04895e1b22',
  name: 'name',
});

console.log(namespace.public_endpoint_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
namespace = client.aisearch.namespaces.create(
    account_id="c3dc5f0b34a14ff8e1b3ec04895e1b22",
    name="name",
)
print(namespace.public_endpoint_id)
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
  namespace, err := client.AISearch.Namespaces.New(context.TODO(), ai_search.NamespaceNewParams{
    AccountID: cloudflare.F("c3dc5f0b34a14ff8e1b3ec04895e1b22"),
    Name: cloudflare.F("name"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", namespace.PublicEndpointID)
}

```

### Terraform

```terraform
# No HCL example is available for cloudflare_ai_search_namespace.
```

## Responses

### 201

Namespace created.

#### Example

```json
{
  "result": {
    "created_at": "2019-08-24T14:15:22Z",
    "description": "Production environment",
    "name": "production",
    "public_endpoint_id": "string",
    "public_endpoint_params": {
      "authorized_hosts": [
        "string"
      ],
      "chat_completions_endpoint": {
        "disabled": false
      },
      "custom_domains": [
        "search.example.com"
      ],
      "default_domain_enabled": true,
      "enabled": false,
      "instances_allowed": [
        "docs",
        "blog"
      ],
      "mcp": {
        "description": "Finds exactly what you're looking for",
        "disabled": false
      },
      "rate_limit": {
        "period_ms": 60000,
        "requests": 1,
        "technique": "fixed"
      },
      "search_endpoint": {
        "disabled": false
      }
    }
  },
  "success": true
}
```

- `result` (`ai-search-create-namespace.response.201.result`; object, required)
  - `created_at` (`ai-search-create-namespace.response.201.result.created_at`; string, required, nullable)
    - format: `date-time`
  - `name` (`ai-search-create-namespace.response.201.result.name`; string, required)
    - pattern: `^[a-z0-9]([a-z0-9-]{0,26}[a-z0-9])?$` · example: `"production"`
  - `description` (`ai-search-create-namespace.response.201.result.description`; string, optional, nullable) — Optional description for the namespace. Max 256 characters.
    - maxLength: `256` · example: `"Production environment"`
  - `public_endpoint_id` (`ai-search-create-namespace.response.201.result.public_endpoint_id`; string, optional, nullable)
  - `public_endpoint_params` (`ai-search-create-namespace.response.201.result.public_endpoint_params`; object, optional, nullable)
    - `authorized_hosts` (`ai-search-create-namespace.response.201.result.public_endpoint_params.authorized_hosts`; array of string, optional)
    - `chat_completions_endpoint` (`ai-search-create-namespace.response.201.result.public_endpoint_params.chat_completions_endpoint`; object, optional)
      - `disabled` (`ai-search-create-namespace.response.201.result.public_endpoint_params.chat_completions_endpoint.disabled`; boolean, optional) — Disable chat completions endpoint for this public endpoint.
        - default: `false`
    - `custom_domains` (`ai-search-create-namespace.response.201.result.public_endpoint_params.custom_domains`; array of string, optional, nullable) — Custom domain hostnames that alias this public endpoint. GET and create responses return the current set; on update (PUT) this field is only echoed back when supplied in the request body, otherwise it is null (omit it to leave domains unchanged).
      - maxLength: `253` · minLength: `1`
    - `default_domain_enabled` (`ai-search-create-namespace.response.201.result.public_endpoint_params.default_domain_enabled`; boolean, optional) — When false, the instance is reachable only via a registered custom domain and the default <public_endpoint_id>.search.ai.cloudflare.com host returns 404. Requires at least one custom domain. Defaults to true. public_endpoint_params is replaced wholesale on update, so resend default_domain_enabled on every update to keep the default host off — omitting it resets to true.
      - default: `true`
    - `enabled` (`ai-search-create-namespace.response.201.result.public_endpoint_params.enabled`; boolean, optional)
      - default: `false`
    - `instances_allowed` (`ai-search-create-namespace.response.201.result.public_endpoint_params.instances_allowed`; array of string, optional) — Instance IDs exposed through the namespace public endpoint. Empty means nothing is searchable. Every ID must reference an existing instance in this namespace, and the list must stay within the account's multi-instance search limit.
      - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · default: `[]` · example: `["docs","blog"]`
    - `mcp` (`ai-search-create-namespace.response.201.result.public_endpoint_params.mcp`; object, optional)
      - `description` (`ai-search-create-namespace.response.201.result.public_endpoint_params.mcp.description`; string, optional)
        - default: `"Finds exactly what you're looking for"`
      - `disabled` (`ai-search-create-namespace.response.201.result.public_endpoint_params.mcp.disabled`; boolean, optional) — Disable MCP endpoint for this public endpoint.
        - default: `false`
    - `rate_limit` (`ai-search-create-namespace.response.201.result.public_endpoint_params.rate_limit`; object, optional)
      - `period_ms` (`ai-search-create-namespace.response.201.result.public_endpoint_params.rate_limit.period_ms`; integer, optional)
        - maximum: `3600000` · minimum: `60000`
      - `requests` (`ai-search-create-namespace.response.201.result.public_endpoint_params.rate_limit.requests`; integer, optional)
        - minimum: `1`
      - `technique` (`ai-search-create-namespace.response.201.result.public_endpoint_params.rate_limit.technique`; string, optional)
        - one of `"fixed"`, `"sliding"`
    - `search_endpoint` (`ai-search-create-namespace.response.201.result.public_endpoint_params.search_endpoint`; object, optional)
      - `disabled` (`ai-search-create-namespace.response.201.result.public_endpoint_params.search_endpoint.disabled`; boolean, optional) — Disable search endpoint for this public endpoint.
        - default: `false`
- `success` (`ai-search-create-namespace.response.201.success`; boolean, required)
  - one of `true`

### 400

Instances allowed contains unknown instances.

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

- `errors` (`ai-search-create-namespace.response.400.errors`; array of object, required)
  - `code` (`ai-search-create-namespace.response.400.errors.code`; number, required)
  - `message` (`ai-search-create-namespace.response.400.errors.message`; string, required)
- `success` (`ai-search-create-namespace.response.400.success`; boolean, required)
  - one of `false`

### 403

Max namespaces reached.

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

- `errors` (`ai-search-create-namespace.response.403.errors`; array of object, required)
  - `code` (`ai-search-create-namespace.response.403.errors.code`; number, required)
  - `message` (`ai-search-create-namespace.response.403.errors.message`; string, required)
- `success` (`ai-search-create-namespace.response.403.success`; boolean, required)
  - one of `false`

### 409

Namespace already exists.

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

- `errors` (`ai-search-create-namespace.response.409.errors`; array of object, required)
  - `code` (`ai-search-create-namespace.response.409.errors.code`; number, required)
  - `message` (`ai-search-create-namespace.response.409.errors.message`; string, required)
- `success` (`ai-search-create-namespace.response.409.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-search/namespace/methods/create/index.md
