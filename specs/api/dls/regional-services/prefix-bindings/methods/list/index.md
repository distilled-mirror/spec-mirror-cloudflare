---
title: "List DLS prefix bindings for an account"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List DLS prefix bindings for an account

Path: API Reference › DLS › Regional Services › Prefix Bindings

`GET /accounts/{account_id}/dls/regional_services/prefix_bindings`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dls/regional_services/prefix_bindings`

List the BYOIP prefix bindings configured for an account.

Accepted token permissions (at least one required): `DLS: Read`, `DLS: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`publicListPrefixBindings.path.account_id`; string, required) — Identifier of a Cloudflare account.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `cursor` (`publicListPrefixBindings.query.cursor`; string, optional) — Opaque token for cursor-based pagination. Omit for the first page. Pass the value from a previous response to fetch the next page.
- `per_page` (`publicListPrefixBindings.query.per_page`; integer, optional)
  - maximum: `100` · minimum: `1` · default: `25`

## Code samples

### cf CLI

```cf
cf dls regional-services prefix-bindings list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dls/regional_services/prefix_bindings \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const prefixBindingListResponse of client.dls.regionalServices.prefixBindings.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(prefixBindingListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.dls.regional_services.prefix_bindings.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  "github.com/cloudflare/cloudflare-go/dls"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.DLS.RegionalServices.PrefixBindings.List(context.TODO(), dls.RegionalServicePrefixBindingListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_dls_prefix_bindings" "example_dls_prefix_bindings" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

List of bindings.

#### Example

```json
{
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
  "result": [
    {
      "cidr": "string",
      "id": "string",
      "prefix_id": "string",
      "region_key": "string"
    }
  ],
  "result_info": {
    "count": 0,
    "cursor": "string",
    "per_page": 0
  },
  "success": true
}
```

- `errors` (`publicListPrefixBindings.response.200.errors`; array of object, required)
  - `code` (`publicListPrefixBindings.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicListPrefixBindings.response.200.errors.message`; string, required)
  - `error_chain` (`publicListPrefixBindings.response.200.errors.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicListPrefixBindings.response.200.errors.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicListPrefixBindings.response.200.errors.error_chain.message`; string, required)
    - `error_chain` (`publicListPrefixBindings.response.200.errors.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `messages` (`publicListPrefixBindings.response.200.messages`; array of object, required)
  - `code` (`publicListPrefixBindings.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicListPrefixBindings.response.200.messages.message`; string, required)
  - `error_chain` (`publicListPrefixBindings.response.200.messages.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicListPrefixBindings.response.200.messages.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicListPrefixBindings.response.200.messages.error_chain.message`; string, required)
    - `error_chain` (`publicListPrefixBindings.response.200.messages.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `result` (`publicListPrefixBindings.response.200.result`; array of object, required)
  - `cidr` (`publicListPrefixBindings.response.200.result.cidr`; string, required) — The CIDR that is bound.
  - `id` (`publicListPrefixBindings.response.200.result.id`; string, required) — The ID of the binding.
  - `prefix_id` (`publicListPrefixBindings.response.200.result.prefix_id`; string, required) — The ID of the parent prefix.
  - `region_key` (`publicListPrefixBindings.response.200.result.region_key`; string, required) — The region key used for the binding.
    - maxLength: `128` · minLength: `1` · pattern: `^[a-z0-9_-]+$`
- `result_info` (`publicListPrefixBindings.response.200.result_info`; object, required)
  - `count` (`publicListPrefixBindings.response.200.result_info.count`; integer, required) — Number of items in the current page.
  - `cursor` (`publicListPrefixBindings.response.200.result_info.cursor`; string, required) — Opaque cursor for the next page. Empty string when there are no more results.
  - `per_page` (`publicListPrefixBindings.response.200.result_info.per_page`; integer, required) — Maximum number of items per page.
- `success` (`publicListPrefixBindings.response.200.success`; boolean, required)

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

- `messages` (`publicListPrefixBindings.response.400.messages`; array of object, required)
  - `code` (`publicListPrefixBindings.response.400.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicListPrefixBindings.response.400.messages.message`; string, required)
  - `error_chain` (`publicListPrefixBindings.response.400.messages.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicListPrefixBindings.response.400.messages.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicListPrefixBindings.response.400.messages.error_chain.message`; string, required)
    - `error_chain` (`publicListPrefixBindings.response.400.messages.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `success` (`publicListPrefixBindings.response.400.success`; boolean, required)
- `errors` (`publicListPrefixBindings.response.400.errors`; array of object, required)
  - minLength: `1`
  - `code` (`publicListPrefixBindings.response.400.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicListPrefixBindings.response.400.errors.message`; string, required)
  - `error_chain` (`publicListPrefixBindings.response.400.errors.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicListPrefixBindings.response.400.errors.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicListPrefixBindings.response.400.errors.error_chain.message`; string, required)
    - `error_chain` (`publicListPrefixBindings.response.400.errors.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `result` (`publicListPrefixBindings.response.400.result`; object, optional, nullable)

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

- `messages` (`publicListPrefixBindings.response.401.messages`; array of object, required)
  - `code` (`publicListPrefixBindings.response.401.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicListPrefixBindings.response.401.messages.message`; string, required)
  - `error_chain` (`publicListPrefixBindings.response.401.messages.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicListPrefixBindings.response.401.messages.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicListPrefixBindings.response.401.messages.error_chain.message`; string, required)
    - `error_chain` (`publicListPrefixBindings.response.401.messages.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `success` (`publicListPrefixBindings.response.401.success`; boolean, required)
- `errors` (`publicListPrefixBindings.response.401.errors`; array of object, required)
  - minLength: `1`
  - `code` (`publicListPrefixBindings.response.401.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicListPrefixBindings.response.401.errors.message`; string, required)
  - `error_chain` (`publicListPrefixBindings.response.401.errors.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicListPrefixBindings.response.401.errors.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicListPrefixBindings.response.401.errors.error_chain.message`; string, required)
    - `error_chain` (`publicListPrefixBindings.response.401.errors.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `result` (`publicListPrefixBindings.response.401.result`; object, optional, nullable)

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

- `messages` (`publicListPrefixBindings.response.403.messages`; array of object, required)
  - `code` (`publicListPrefixBindings.response.403.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicListPrefixBindings.response.403.messages.message`; string, required)
  - `error_chain` (`publicListPrefixBindings.response.403.messages.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicListPrefixBindings.response.403.messages.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicListPrefixBindings.response.403.messages.error_chain.message`; string, required)
    - `error_chain` (`publicListPrefixBindings.response.403.messages.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `success` (`publicListPrefixBindings.response.403.success`; boolean, required)
- `errors` (`publicListPrefixBindings.response.403.errors`; array of object, required)
  - minLength: `1`
  - `code` (`publicListPrefixBindings.response.403.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicListPrefixBindings.response.403.errors.message`; string, required)
  - `error_chain` (`publicListPrefixBindings.response.403.errors.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicListPrefixBindings.response.403.errors.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicListPrefixBindings.response.403.errors.error_chain.message`; string, required)
    - `error_chain` (`publicListPrefixBindings.response.403.errors.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `result` (`publicListPrefixBindings.response.403.result`; object, optional, nullable)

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

- `messages` (`publicListPrefixBindings.response.500.messages`; array of object, required)
  - `code` (`publicListPrefixBindings.response.500.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicListPrefixBindings.response.500.messages.message`; string, required)
  - `error_chain` (`publicListPrefixBindings.response.500.messages.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicListPrefixBindings.response.500.messages.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicListPrefixBindings.response.500.messages.error_chain.message`; string, required)
    - `error_chain` (`publicListPrefixBindings.response.500.messages.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `success` (`publicListPrefixBindings.response.500.success`; boolean, required)
- `errors` (`publicListPrefixBindings.response.500.errors`; array of object, required)
  - minLength: `1`
  - `code` (`publicListPrefixBindings.response.500.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicListPrefixBindings.response.500.errors.message`; string, required)
  - `error_chain` (`publicListPrefixBindings.response.500.errors.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicListPrefixBindings.response.500.errors.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicListPrefixBindings.response.500.errors.error_chain.message`; string, required)
    - `error_chain` (`publicListPrefixBindings.response.500.errors.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `result` (`publicListPrefixBindings.response.500.result`; object, optional, nullable)


Source: https://docs.cf-api-docs.workers.dev/api/dls/regional-services/prefix-bindings/methods/list/index.md
