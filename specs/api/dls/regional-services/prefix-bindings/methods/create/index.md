---
title: "Create a DLS prefix binding"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a DLS prefix binding

Path: API Reference › DLS › Regional Services › Prefix Bindings

`POST /accounts/{account_id}/dls/regional_services/prefix_bindings`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dls/regional_services/prefix_bindings`

Bind a CIDR from a BYOIP prefix to a region.

This requires the **IP Prefixes Write** permission in addition to **DLS Write**, because the binding is created against a BYOIP prefix in Addressing.

Accepted token permissions (at least one required): `DLS: Write`, `IP Prefixes: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`publicCreatePrefixBinding.path.account_id`; string, required) — Identifier of a Cloudflare account.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `cidr` (`publicCreatePrefixBinding.cidr`; string, required) — IP prefix in CIDR notation to bind.
  - example: `"10.0.1.0/24"`
- `prefix_id` (`publicCreatePrefixBinding.prefix_id`; string, required) — The ID of the parent IP prefix that contains the CIDR.
  - maxLength: `64` · example: `"a1b2c3d4-e5f6-7890-abcd-ef1234567890"`
- `region_key` (`publicCreatePrefixBinding.region_key`; string, required) — Region key from managed regions (e.g., "us", "eu").
  - maxLength: `128` · minLength: `1` · pattern: `^[a-z0-9_-]+$` · example: `"eu"`

## Example request

```json
{
  "cidr": "10.0.1.0/24",
  "prefix_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "region_key": "eu"
}
```

## Code samples

### cf CLI

```cf
cf dls regional-services prefix-bindings create \
    --cidr <cidr> \
    --prefix-id <prefix-id> \
    --region-key <region-key>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dls/regional_services/prefix_bindings \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"cidr":"10.0.1.0/24","prefix_id":"a1b2c3d4-e5f6-7890-abcd-ef1234567890","region_key":"eu"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const prefixBinding = await client.dls.regionalServices.prefixBindings.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  cidr: '10.0.1.0/24',
  prefix_id: 'a1b2c3d4-e5f6-7890-abcd-ef1234567890',
  region_key: 'eu',
});

console.log(prefixBinding.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
prefix_binding = client.dls.regional_services.prefix_bindings.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    cidr="10.0.1.0/24",
    prefix_id="a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    region_key="eu",
)
print(prefix_binding.id)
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
  prefixBinding, err := client.DLS.RegionalServices.PrefixBindings.New(context.TODO(), dls.RegionalServicePrefixBindingNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    CIDR: cloudflare.F("10.0.1.0/24"),
    PrefixID: cloudflare.F("a1b2c3d4-e5f6-7890-abcd-ef1234567890"),
    RegionKey: cloudflare.F("eu"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", prefixBinding.ID)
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

### 201

Binding created.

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

- `messages` (`publicCreatePrefixBinding.response.201.messages`; array of object, required)
  - `code` (`publicCreatePrefixBinding.response.201.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicCreatePrefixBinding.response.201.messages.message`; string, required)
  - `error_chain` (`publicCreatePrefixBinding.response.201.messages.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicCreatePrefixBinding.response.201.messages.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicCreatePrefixBinding.response.201.messages.error_chain.message`; string, required)
    - `error_chain` (`publicCreatePrefixBinding.response.201.messages.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `success` (`publicCreatePrefixBinding.response.201.success`; boolean, required)
- `result` (`publicCreatePrefixBinding.response.201.result`; object, required)
  - `cidr` (`publicCreatePrefixBinding.response.201.result.cidr`; string, required) — The CIDR that is bound.
  - `id` (`publicCreatePrefixBinding.response.201.result.id`; string, required) — The ID of the binding.
  - `prefix_id` (`publicCreatePrefixBinding.response.201.result.prefix_id`; string, required) — The ID of the parent prefix.
  - `region_key` (`publicCreatePrefixBinding.response.201.result.region_key`; string, required) — The region key used for the binding.
    - maxLength: `128` · minLength: `1` · pattern: `^[a-z0-9_-]+$`
- `errors` (`publicCreatePrefixBinding.response.201.errors`; array of object, optional)
  - maxLength: `0`
  - `code` (`publicCreatePrefixBinding.response.201.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicCreatePrefixBinding.response.201.errors.message`; string, required)
  - `error_chain` (`publicCreatePrefixBinding.response.201.errors.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicCreatePrefixBinding.response.201.errors.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicCreatePrefixBinding.response.201.errors.error_chain.message`; string, required)
    - `error_chain` (`publicCreatePrefixBinding.response.201.errors.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.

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

- `messages` (`publicCreatePrefixBinding.response.400.messages`; array of object, required)
  - `code` (`publicCreatePrefixBinding.response.400.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicCreatePrefixBinding.response.400.messages.message`; string, required)
  - `error_chain` (`publicCreatePrefixBinding.response.400.messages.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicCreatePrefixBinding.response.400.messages.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicCreatePrefixBinding.response.400.messages.error_chain.message`; string, required)
    - `error_chain` (`publicCreatePrefixBinding.response.400.messages.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `success` (`publicCreatePrefixBinding.response.400.success`; boolean, required)
- `errors` (`publicCreatePrefixBinding.response.400.errors`; array of object, required)
  - minLength: `1`
  - `code` (`publicCreatePrefixBinding.response.400.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicCreatePrefixBinding.response.400.errors.message`; string, required)
  - `error_chain` (`publicCreatePrefixBinding.response.400.errors.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicCreatePrefixBinding.response.400.errors.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicCreatePrefixBinding.response.400.errors.error_chain.message`; string, required)
    - `error_chain` (`publicCreatePrefixBinding.response.400.errors.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `result` (`publicCreatePrefixBinding.response.400.result`; object, optional, nullable)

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

- `messages` (`publicCreatePrefixBinding.response.401.messages`; array of object, required)
  - `code` (`publicCreatePrefixBinding.response.401.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicCreatePrefixBinding.response.401.messages.message`; string, required)
  - `error_chain` (`publicCreatePrefixBinding.response.401.messages.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicCreatePrefixBinding.response.401.messages.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicCreatePrefixBinding.response.401.messages.error_chain.message`; string, required)
    - `error_chain` (`publicCreatePrefixBinding.response.401.messages.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `success` (`publicCreatePrefixBinding.response.401.success`; boolean, required)
- `errors` (`publicCreatePrefixBinding.response.401.errors`; array of object, required)
  - minLength: `1`
  - `code` (`publicCreatePrefixBinding.response.401.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicCreatePrefixBinding.response.401.errors.message`; string, required)
  - `error_chain` (`publicCreatePrefixBinding.response.401.errors.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicCreatePrefixBinding.response.401.errors.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicCreatePrefixBinding.response.401.errors.error_chain.message`; string, required)
    - `error_chain` (`publicCreatePrefixBinding.response.401.errors.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `result` (`publicCreatePrefixBinding.response.401.result`; object, optional, nullable)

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

- `messages` (`publicCreatePrefixBinding.response.403.messages`; array of object, required)
  - `code` (`publicCreatePrefixBinding.response.403.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicCreatePrefixBinding.response.403.messages.message`; string, required)
  - `error_chain` (`publicCreatePrefixBinding.response.403.messages.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicCreatePrefixBinding.response.403.messages.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicCreatePrefixBinding.response.403.messages.error_chain.message`; string, required)
    - `error_chain` (`publicCreatePrefixBinding.response.403.messages.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `success` (`publicCreatePrefixBinding.response.403.success`; boolean, required)
- `errors` (`publicCreatePrefixBinding.response.403.errors`; array of object, required)
  - minLength: `1`
  - `code` (`publicCreatePrefixBinding.response.403.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicCreatePrefixBinding.response.403.errors.message`; string, required)
  - `error_chain` (`publicCreatePrefixBinding.response.403.errors.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicCreatePrefixBinding.response.403.errors.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicCreatePrefixBinding.response.403.errors.error_chain.message`; string, required)
    - `error_chain` (`publicCreatePrefixBinding.response.403.errors.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `result` (`publicCreatePrefixBinding.response.403.result`; object, optional, nullable)

### 409

Conflict.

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

- `messages` (`publicCreatePrefixBinding.response.409.messages`; array of object, required)
  - `code` (`publicCreatePrefixBinding.response.409.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicCreatePrefixBinding.response.409.messages.message`; string, required)
  - `error_chain` (`publicCreatePrefixBinding.response.409.messages.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicCreatePrefixBinding.response.409.messages.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicCreatePrefixBinding.response.409.messages.error_chain.message`; string, required)
    - `error_chain` (`publicCreatePrefixBinding.response.409.messages.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `success` (`publicCreatePrefixBinding.response.409.success`; boolean, required)
- `errors` (`publicCreatePrefixBinding.response.409.errors`; array of object, required)
  - minLength: `1`
  - `code` (`publicCreatePrefixBinding.response.409.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicCreatePrefixBinding.response.409.errors.message`; string, required)
  - `error_chain` (`publicCreatePrefixBinding.response.409.errors.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicCreatePrefixBinding.response.409.errors.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicCreatePrefixBinding.response.409.errors.error_chain.message`; string, required)
    - `error_chain` (`publicCreatePrefixBinding.response.409.errors.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `result` (`publicCreatePrefixBinding.response.409.result`; object, optional, nullable)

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

- `messages` (`publicCreatePrefixBinding.response.500.messages`; array of object, required)
  - `code` (`publicCreatePrefixBinding.response.500.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicCreatePrefixBinding.response.500.messages.message`; string, required)
  - `error_chain` (`publicCreatePrefixBinding.response.500.messages.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicCreatePrefixBinding.response.500.messages.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicCreatePrefixBinding.response.500.messages.error_chain.message`; string, required)
    - `error_chain` (`publicCreatePrefixBinding.response.500.messages.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `success` (`publicCreatePrefixBinding.response.500.success`; boolean, required)
- `errors` (`publicCreatePrefixBinding.response.500.errors`; array of object, required)
  - minLength: `1`
  - `code` (`publicCreatePrefixBinding.response.500.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicCreatePrefixBinding.response.500.errors.message`; string, required)
  - `error_chain` (`publicCreatePrefixBinding.response.500.errors.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicCreatePrefixBinding.response.500.errors.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicCreatePrefixBinding.response.500.errors.error_chain.message`; string, required)
    - `error_chain` (`publicCreatePrefixBinding.response.500.errors.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `result` (`publicCreatePrefixBinding.response.500.result`; object, optional, nullable)


Source: https://docs.cf-api-docs.workers.dev/api/dls/regional-services/prefix-bindings/methods/create/index.md
