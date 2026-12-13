---
title: "Delete a DLS prefix binding"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a DLS prefix binding

Path: API Reference › DLS › Regional Services › Prefix Bindings

`DELETE /accounts/{account_id}/dls/regional_services/prefix_bindings/{binding_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dls/regional_services/prefix_bindings/{binding_id}`

Delete a BYOIP prefix binding.

Like creating a binding, this requires **IP Prefixes Write** in addition to **DLS Write**.

Accepted token permissions (at least one required): `DLS: Write`, `IP Prefixes: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`publicDeletePrefixBinding.path.account_id`; string, required) — Identifier of a Cloudflare account.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `binding_id` (`publicDeletePrefixBinding.path.binding_id`; string, required) — Unique identifier for the prefix binding.
  - example: `"a1b2c3d4-e5f6-7890-abcd-ef1234567890"`

## Code samples

### cf CLI

```cf
cf dls regional-services prefix-bindings delete <binding-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dls/regional_services/prefix_bindings/$BINDING_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const prefixBinding = await client.dls.regionalServices.prefixBindings.delete(
  'a1b2c3d4-e5f6-7890-abcd-ef1234567890',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(prefixBinding.messages);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
prefix_binding = client.dls.regional_services.prefix_bindings.delete(
    binding_id="a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(prefix_binding.messages)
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
  prefixBinding, err := client.DLS.RegionalServices.PrefixBindings.Delete(
    context.TODO(),
    "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    dls.RegionalServicePrefixBindingDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", prefixBinding.Messages)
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

Binding deleted successfully.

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
  ]
}
```

- `messages` (`publicDeletePrefixBinding.response.200.messages`; array of object, required)
  - `code` (`publicDeletePrefixBinding.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicDeletePrefixBinding.response.200.messages.message`; string, required)
  - `error_chain` (`publicDeletePrefixBinding.response.200.messages.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicDeletePrefixBinding.response.200.messages.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicDeletePrefixBinding.response.200.messages.error_chain.message`; string, required)
    - `error_chain` (`publicDeletePrefixBinding.response.200.messages.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `success` (`publicDeletePrefixBinding.response.200.success`; boolean, required)
- `errors` (`publicDeletePrefixBinding.response.200.errors`; array of object, optional)
  - maxLength: `0`
  - `code` (`publicDeletePrefixBinding.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicDeletePrefixBinding.response.200.errors.message`; string, required)
  - `error_chain` (`publicDeletePrefixBinding.response.200.errors.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicDeletePrefixBinding.response.200.errors.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicDeletePrefixBinding.response.200.errors.error_chain.message`; string, required)
    - `error_chain` (`publicDeletePrefixBinding.response.200.errors.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.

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

- `messages` (`publicDeletePrefixBinding.response.401.messages`; array of object, required)
  - `code` (`publicDeletePrefixBinding.response.401.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicDeletePrefixBinding.response.401.messages.message`; string, required)
  - `error_chain` (`publicDeletePrefixBinding.response.401.messages.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicDeletePrefixBinding.response.401.messages.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicDeletePrefixBinding.response.401.messages.error_chain.message`; string, required)
    - `error_chain` (`publicDeletePrefixBinding.response.401.messages.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `success` (`publicDeletePrefixBinding.response.401.success`; boolean, required)
- `errors` (`publicDeletePrefixBinding.response.401.errors`; array of object, required)
  - minLength: `1`
  - `code` (`publicDeletePrefixBinding.response.401.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicDeletePrefixBinding.response.401.errors.message`; string, required)
  - `error_chain` (`publicDeletePrefixBinding.response.401.errors.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicDeletePrefixBinding.response.401.errors.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicDeletePrefixBinding.response.401.errors.error_chain.message`; string, required)
    - `error_chain` (`publicDeletePrefixBinding.response.401.errors.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `result` (`publicDeletePrefixBinding.response.401.result`; object, optional, nullable)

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

- `messages` (`publicDeletePrefixBinding.response.403.messages`; array of object, required)
  - `code` (`publicDeletePrefixBinding.response.403.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicDeletePrefixBinding.response.403.messages.message`; string, required)
  - `error_chain` (`publicDeletePrefixBinding.response.403.messages.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicDeletePrefixBinding.response.403.messages.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicDeletePrefixBinding.response.403.messages.error_chain.message`; string, required)
    - `error_chain` (`publicDeletePrefixBinding.response.403.messages.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `success` (`publicDeletePrefixBinding.response.403.success`; boolean, required)
- `errors` (`publicDeletePrefixBinding.response.403.errors`; array of object, required)
  - minLength: `1`
  - `code` (`publicDeletePrefixBinding.response.403.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicDeletePrefixBinding.response.403.errors.message`; string, required)
  - `error_chain` (`publicDeletePrefixBinding.response.403.errors.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicDeletePrefixBinding.response.403.errors.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicDeletePrefixBinding.response.403.errors.error_chain.message`; string, required)
    - `error_chain` (`publicDeletePrefixBinding.response.403.errors.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `result` (`publicDeletePrefixBinding.response.403.result`; object, optional, nullable)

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

- `messages` (`publicDeletePrefixBinding.response.404.messages`; array of object, required)
  - `code` (`publicDeletePrefixBinding.response.404.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicDeletePrefixBinding.response.404.messages.message`; string, required)
  - `error_chain` (`publicDeletePrefixBinding.response.404.messages.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicDeletePrefixBinding.response.404.messages.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicDeletePrefixBinding.response.404.messages.error_chain.message`; string, required)
    - `error_chain` (`publicDeletePrefixBinding.response.404.messages.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `success` (`publicDeletePrefixBinding.response.404.success`; boolean, required)
- `errors` (`publicDeletePrefixBinding.response.404.errors`; array of object, required)
  - minLength: `1`
  - `code` (`publicDeletePrefixBinding.response.404.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicDeletePrefixBinding.response.404.errors.message`; string, required)
  - `error_chain` (`publicDeletePrefixBinding.response.404.errors.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicDeletePrefixBinding.response.404.errors.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicDeletePrefixBinding.response.404.errors.error_chain.message`; string, required)
    - `error_chain` (`publicDeletePrefixBinding.response.404.errors.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `result` (`publicDeletePrefixBinding.response.404.result`; object, optional, nullable)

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

- `messages` (`publicDeletePrefixBinding.response.500.messages`; array of object, required)
  - `code` (`publicDeletePrefixBinding.response.500.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicDeletePrefixBinding.response.500.messages.message`; string, required)
  - `error_chain` (`publicDeletePrefixBinding.response.500.messages.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicDeletePrefixBinding.response.500.messages.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicDeletePrefixBinding.response.500.messages.error_chain.message`; string, required)
    - `error_chain` (`publicDeletePrefixBinding.response.500.messages.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `success` (`publicDeletePrefixBinding.response.500.success`; boolean, required)
- `errors` (`publicDeletePrefixBinding.response.500.errors`; array of object, required)
  - minLength: `1`
  - `code` (`publicDeletePrefixBinding.response.500.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicDeletePrefixBinding.response.500.errors.message`; string, required)
  - `error_chain` (`publicDeletePrefixBinding.response.500.errors.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicDeletePrefixBinding.response.500.errors.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicDeletePrefixBinding.response.500.errors.error_chain.message`; string, required)
    - `error_chain` (`publicDeletePrefixBinding.response.500.errors.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `result` (`publicDeletePrefixBinding.response.500.result`; object, optional, nullable)


Source: https://docs.cf-api-docs.workers.dev/api/dls/regional-services/prefix-bindings/methods/delete/index.md
