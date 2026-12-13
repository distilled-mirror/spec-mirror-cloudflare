---
title: "Update a DLS prefix binding"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a DLS prefix binding

Path: API Reference › DLS › Regional Services › Prefix Bindings

`PATCH /accounts/{account_id}/dls/regional_services/prefix_bindings/{binding_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dls/regional_services/prefix_bindings/{binding_id}`

Update the region of an existing BYOIP prefix binding.

Like creating a binding, this requires **IP Prefixes Write** in addition to **DLS Write**.

Accepted token permissions (at least one required): `DLS: Write`, `IP Prefixes: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`publicPatchPrefixBinding.path.account_id`; string, required) — Identifier of a Cloudflare account.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `binding_id` (`publicPatchPrefixBinding.path.binding_id`; string, required) — Unique identifier for the prefix binding.
  - example: `"a1b2c3d4-e5f6-7890-abcd-ef1234567890"`

## Request body

_Required._

- `region_key` (`publicPatchPrefixBinding.region_key`; string, required) — New region key to assign (e.g., "us", "eu", "cfcanary").
  - maxLength: `128` · minLength: `1` · pattern: `^[a-z0-9_-]+$` · example: `"eu"`

## Example request

```json
{
  "region_key": "eu"
}
```

## Code samples

### cf CLI

```cf
cf dls regional-services prefix-bindings edit <binding-id> \
    --region-key <region-key>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dls/regional_services/prefix_bindings/$BINDING_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"region_key":"eu"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.dls.regionalServices.prefixBindings.edit(
  'a1b2c3d4-e5f6-7890-abcd-ef1234567890',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353', region_key: 'eu' },
);

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.dls.regional_services.prefix_bindings.edit(
    binding_id="a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    region_key="eu",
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
  "github.com/cloudflare/cloudflare-go/dls"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.DLS.RegionalServices.PrefixBindings.Edit(
    context.TODO(),
    "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    dls.RegionalServicePrefixBindingEditParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      RegionKey: cloudflare.F("eu"),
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
resource "cloudflare_dls_prefix_binding" "example_dls_prefix_binding" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  cidr = "10.0.1.0/24"
  prefix_id = "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
  region_key = "eu"
}

# Import an existing cloudflare_dls_prefix_binding:
# terraform import cloudflare_dls_prefix_binding.example '<account_id>/<binding_id>'
```

## Responses

### 200

Binding updated.

#### Example

```json
{
  "messages": [
    {
      "code": 1000,
      "error_chain": [
        {
          "code": 1000,
          "error_chain": [],
          "message": "string"
        }
      ],
      "message": "string"
    }
  ],
  "success": true,
  "errors": [
    {
      "code": 1000,
      "error_chain": [
        {
          "code": 1000,
          "error_chain": [],
          "message": "string"
        }
      ],
      "message": "string"
    }
  ],
  "result": {
    "cidr": "string",
    "id": "string",
    "prefix_id": "string",
    "region_key": "string"
  }
}
```

- `messages` (`publicPatchPrefixBinding.response.200.messages`; array of object, required)
  - `code` (`publicPatchPrefixBinding.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicPatchPrefixBinding.response.200.messages.message`; string, required)
  - `error_chain` (`publicPatchPrefixBinding.response.200.messages.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicPatchPrefixBinding.response.200.messages.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicPatchPrefixBinding.response.200.messages.error_chain.message`; string, required)
    - `error_chain` (`publicPatchPrefixBinding.response.200.messages.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `success` (`publicPatchPrefixBinding.response.200.success`; boolean, required)
- `result` (`publicPatchPrefixBinding.response.200.result`; object, required)
  - `cidr` (`publicPatchPrefixBinding.response.200.result.cidr`; string, required) — The CIDR that is bound.
  - `id` (`publicPatchPrefixBinding.response.200.result.id`; string, required) — The ID of the binding.
  - `prefix_id` (`publicPatchPrefixBinding.response.200.result.prefix_id`; string, required) — The ID of the parent prefix.
  - `region_key` (`publicPatchPrefixBinding.response.200.result.region_key`; string, required) — The region key used for the binding.
    - maxLength: `128` · minLength: `1` · pattern: `^[a-z0-9_-]+$`
- `errors` (`publicPatchPrefixBinding.response.200.errors`; array of object, optional)
  - maxLength: `0`
  - `code` (`publicPatchPrefixBinding.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicPatchPrefixBinding.response.200.errors.message`; string, required)
  - `error_chain` (`publicPatchPrefixBinding.response.200.errors.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicPatchPrefixBinding.response.200.errors.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicPatchPrefixBinding.response.200.errors.error_chain.message`; string, required)
    - `error_chain` (`publicPatchPrefixBinding.response.200.errors.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.

### 400

Bad request.

#### Example

```json
{
  "messages": [
    {
      "code": 1000,
      "error_chain": [
        {
          "code": 1000,
          "error_chain": [],
          "message": "string"
        }
      ],
      "message": "string"
    }
  ],
  "success": true,
  "errors": [
    {
      "code": 1000,
      "error_chain": [
        {
          "code": 1000,
          "error_chain": [],
          "message": "string"
        }
      ],
      "message": "string"
    }
  ],
  "result": {}
}
```

- `messages` (`publicPatchPrefixBinding.response.400.messages`; array of object, required)
  - `code` (`publicPatchPrefixBinding.response.400.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicPatchPrefixBinding.response.400.messages.message`; string, required)
  - `error_chain` (`publicPatchPrefixBinding.response.400.messages.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicPatchPrefixBinding.response.400.messages.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicPatchPrefixBinding.response.400.messages.error_chain.message`; string, required)
    - `error_chain` (`publicPatchPrefixBinding.response.400.messages.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `success` (`publicPatchPrefixBinding.response.400.success`; boolean, required)
- `errors` (`publicPatchPrefixBinding.response.400.errors`; array of object, required)
  - minLength: `1`
  - `code` (`publicPatchPrefixBinding.response.400.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicPatchPrefixBinding.response.400.errors.message`; string, required)
  - `error_chain` (`publicPatchPrefixBinding.response.400.errors.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicPatchPrefixBinding.response.400.errors.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicPatchPrefixBinding.response.400.errors.error_chain.message`; string, required)
    - `error_chain` (`publicPatchPrefixBinding.response.400.errors.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `result` (`publicPatchPrefixBinding.response.400.result`; object, optional, nullable)

### 401

Unauthorized.

#### Example

```json
{
  "messages": [
    {
      "code": 1000,
      "error_chain": [
        {
          "code": 1000,
          "error_chain": [],
          "message": "string"
        }
      ],
      "message": "string"
    }
  ],
  "success": true,
  "errors": [
    {
      "code": 1000,
      "error_chain": [
        {
          "code": 1000,
          "error_chain": [],
          "message": "string"
        }
      ],
      "message": "string"
    }
  ],
  "result": {}
}
```

- `messages` (`publicPatchPrefixBinding.response.401.messages`; array of object, required)
  - `code` (`publicPatchPrefixBinding.response.401.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicPatchPrefixBinding.response.401.messages.message`; string, required)
  - `error_chain` (`publicPatchPrefixBinding.response.401.messages.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicPatchPrefixBinding.response.401.messages.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicPatchPrefixBinding.response.401.messages.error_chain.message`; string, required)
    - `error_chain` (`publicPatchPrefixBinding.response.401.messages.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `success` (`publicPatchPrefixBinding.response.401.success`; boolean, required)
- `errors` (`publicPatchPrefixBinding.response.401.errors`; array of object, required)
  - minLength: `1`
  - `code` (`publicPatchPrefixBinding.response.401.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicPatchPrefixBinding.response.401.errors.message`; string, required)
  - `error_chain` (`publicPatchPrefixBinding.response.401.errors.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicPatchPrefixBinding.response.401.errors.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicPatchPrefixBinding.response.401.errors.error_chain.message`; string, required)
    - `error_chain` (`publicPatchPrefixBinding.response.401.errors.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `result` (`publicPatchPrefixBinding.response.401.result`; object, optional, nullable)

### 403

Forbidden.

#### Example

```json
{
  "messages": [
    {
      "code": 1000,
      "error_chain": [
        {
          "code": 1000,
          "error_chain": [],
          "message": "string"
        }
      ],
      "message": "string"
    }
  ],
  "success": true,
  "errors": [
    {
      "code": 1000,
      "error_chain": [
        {
          "code": 1000,
          "error_chain": [],
          "message": "string"
        }
      ],
      "message": "string"
    }
  ],
  "result": {}
}
```

- `messages` (`publicPatchPrefixBinding.response.403.messages`; array of object, required)
  - `code` (`publicPatchPrefixBinding.response.403.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicPatchPrefixBinding.response.403.messages.message`; string, required)
  - `error_chain` (`publicPatchPrefixBinding.response.403.messages.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicPatchPrefixBinding.response.403.messages.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicPatchPrefixBinding.response.403.messages.error_chain.message`; string, required)
    - `error_chain` (`publicPatchPrefixBinding.response.403.messages.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `success` (`publicPatchPrefixBinding.response.403.success`; boolean, required)
- `errors` (`publicPatchPrefixBinding.response.403.errors`; array of object, required)
  - minLength: `1`
  - `code` (`publicPatchPrefixBinding.response.403.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicPatchPrefixBinding.response.403.errors.message`; string, required)
  - `error_chain` (`publicPatchPrefixBinding.response.403.errors.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicPatchPrefixBinding.response.403.errors.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicPatchPrefixBinding.response.403.errors.error_chain.message`; string, required)
    - `error_chain` (`publicPatchPrefixBinding.response.403.errors.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `result` (`publicPatchPrefixBinding.response.403.result`; object, optional, nullable)

### 404

Not found.

#### Example

```json
{
  "messages": [
    {
      "code": 1000,
      "error_chain": [
        {
          "code": 1000,
          "error_chain": [],
          "message": "string"
        }
      ],
      "message": "string"
    }
  ],
  "success": true,
  "errors": [
    {
      "code": 1000,
      "error_chain": [
        {
          "code": 1000,
          "error_chain": [],
          "message": "string"
        }
      ],
      "message": "string"
    }
  ],
  "result": {}
}
```

- `messages` (`publicPatchPrefixBinding.response.404.messages`; array of object, required)
  - `code` (`publicPatchPrefixBinding.response.404.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicPatchPrefixBinding.response.404.messages.message`; string, required)
  - `error_chain` (`publicPatchPrefixBinding.response.404.messages.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicPatchPrefixBinding.response.404.messages.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicPatchPrefixBinding.response.404.messages.error_chain.message`; string, required)
    - `error_chain` (`publicPatchPrefixBinding.response.404.messages.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `success` (`publicPatchPrefixBinding.response.404.success`; boolean, required)
- `errors` (`publicPatchPrefixBinding.response.404.errors`; array of object, required)
  - minLength: `1`
  - `code` (`publicPatchPrefixBinding.response.404.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicPatchPrefixBinding.response.404.errors.message`; string, required)
  - `error_chain` (`publicPatchPrefixBinding.response.404.errors.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicPatchPrefixBinding.response.404.errors.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicPatchPrefixBinding.response.404.errors.error_chain.message`; string, required)
    - `error_chain` (`publicPatchPrefixBinding.response.404.errors.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `result` (`publicPatchPrefixBinding.response.404.result`; object, optional, nullable)

### 500

Internal server error.

#### Example

```json
{
  "messages": [
    {
      "code": 1000,
      "error_chain": [
        {
          "code": 1000,
          "error_chain": [],
          "message": "string"
        }
      ],
      "message": "string"
    }
  ],
  "success": true,
  "errors": [
    {
      "code": 1000,
      "error_chain": [
        {
          "code": 1000,
          "error_chain": [],
          "message": "string"
        }
      ],
      "message": "string"
    }
  ],
  "result": {}
}
```

- `messages` (`publicPatchPrefixBinding.response.500.messages`; array of object, required)
  - `code` (`publicPatchPrefixBinding.response.500.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicPatchPrefixBinding.response.500.messages.message`; string, required)
  - `error_chain` (`publicPatchPrefixBinding.response.500.messages.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicPatchPrefixBinding.response.500.messages.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicPatchPrefixBinding.response.500.messages.error_chain.message`; string, required)
    - `error_chain` (`publicPatchPrefixBinding.response.500.messages.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `success` (`publicPatchPrefixBinding.response.500.success`; boolean, required)
- `errors` (`publicPatchPrefixBinding.response.500.errors`; array of object, required)
  - minLength: `1`
  - `code` (`publicPatchPrefixBinding.response.500.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicPatchPrefixBinding.response.500.errors.message`; string, required)
  - `error_chain` (`publicPatchPrefixBinding.response.500.errors.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicPatchPrefixBinding.response.500.errors.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicPatchPrefixBinding.response.500.errors.error_chain.message`; string, required)
    - `error_chain` (`publicPatchPrefixBinding.response.500.errors.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `result` (`publicPatchPrefixBinding.response.500.result`; object, optional, nullable)


Source: https://docs.cf-api-docs.workers.dev/api/dls/regional-services/prefix-bindings/methods/edit/index.md
