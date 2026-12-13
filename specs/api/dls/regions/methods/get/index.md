---
title: "Get a DLS region"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a DLS region

Path: API Reference › DLS › Regions

`GET /accounts/{account_id}/dls/regions/{region_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dls/regions/{region_id}`

Retrieve a single DLS region (managed or custom) by ID or region key.

Accepted token permissions (at least one required): `DLS: Read`, `DLS: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`publicGetRegion.path.account_id`; string, required) — Identifier of a Cloudflare account.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `region_id` (`publicGetRegion.path.region_id`; string, required) — UUID of the region (custom or managed) or region_key of a managed region.
  - maxLength: `255` · example: `"a1b2c3d4-e5f6-7890-abcd-ef1234567890"`

## Code samples

### cf CLI

```cf
cf dls regions get <region-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dls/regions/$REGION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const region = await client.dls.regions.get('a1b2c3d4-e5f6-7890-abcd-ef1234567890', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(region.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
region = client.dls.regions.get(
    region_id="a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(region.id)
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
  region, err := client.DLS.Regions.Get(
    context.TODO(),
    "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    dls.RegionGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", region.ID)
}

```

## Responses

### 200

Region found.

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
    "created_on": "2019-08-24T14:15:22Z",
    "id": "string",
    "modified_on": "2019-08-24T14:15:22Z",
    "name": "string",
    "region_key": "string",
    "version": 0,
    "version_created_on": "2019-08-24T14:15:22Z"
  }
}
```

- `messages` (`publicGetRegion.response.200.messages`; array of object, required)
  - `code` (`publicGetRegion.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicGetRegion.response.200.messages.message`; string, required)
  - `error_chain` (`publicGetRegion.response.200.messages.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicGetRegion.response.200.messages.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicGetRegion.response.200.messages.error_chain.message`; string, required)
    - `error_chain` (`publicGetRegion.response.200.messages.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `success` (`publicGetRegion.response.200.success`; boolean, required)
- `result` (`publicGetRegion.response.200.result`; object, required)
  - `created_on` (`publicGetRegion.response.200.result.created_on`; string, required)
    - format: `date-time`
  - `id` (`publicGetRegion.response.200.result.id`; string, required)
  - `modified_on` (`publicGetRegion.response.200.result.modified_on`; string, required)
    - format: `date-time`
  - `name` (`publicGetRegion.response.200.result.name`; string, required)
  - `region_key` (`publicGetRegion.response.200.result.region_key`; string, required)
    - maxLength: `128` · minLength: `1` · pattern: `^[a-z0-9_-]+$`
  - `version` (`publicGetRegion.response.200.result.version`; integer, required)
  - `version_created_on` (`publicGetRegion.response.200.result.version_created_on`; string, required)
    - format: `date-time`
- `errors` (`publicGetRegion.response.200.errors`; array of object, optional)
  - maxLength: `0`
  - `code` (`publicGetRegion.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicGetRegion.response.200.errors.message`; string, required)
  - `error_chain` (`publicGetRegion.response.200.errors.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicGetRegion.response.200.errors.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicGetRegion.response.200.errors.error_chain.message`; string, required)
    - `error_chain` (`publicGetRegion.response.200.errors.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.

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

- `messages` (`publicGetRegion.response.401.messages`; array of object, required)
  - `code` (`publicGetRegion.response.401.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicGetRegion.response.401.messages.message`; string, required)
  - `error_chain` (`publicGetRegion.response.401.messages.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicGetRegion.response.401.messages.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicGetRegion.response.401.messages.error_chain.message`; string, required)
    - `error_chain` (`publicGetRegion.response.401.messages.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `success` (`publicGetRegion.response.401.success`; boolean, required)
- `errors` (`publicGetRegion.response.401.errors`; array of object, required)
  - minLength: `1`
  - `code` (`publicGetRegion.response.401.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicGetRegion.response.401.errors.message`; string, required)
  - `error_chain` (`publicGetRegion.response.401.errors.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicGetRegion.response.401.errors.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicGetRegion.response.401.errors.error_chain.message`; string, required)
    - `error_chain` (`publicGetRegion.response.401.errors.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `result` (`publicGetRegion.response.401.result`; object, optional, nullable)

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

- `messages` (`publicGetRegion.response.403.messages`; array of object, required)
  - `code` (`publicGetRegion.response.403.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicGetRegion.response.403.messages.message`; string, required)
  - `error_chain` (`publicGetRegion.response.403.messages.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicGetRegion.response.403.messages.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicGetRegion.response.403.messages.error_chain.message`; string, required)
    - `error_chain` (`publicGetRegion.response.403.messages.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `success` (`publicGetRegion.response.403.success`; boolean, required)
- `errors` (`publicGetRegion.response.403.errors`; array of object, required)
  - minLength: `1`
  - `code` (`publicGetRegion.response.403.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicGetRegion.response.403.errors.message`; string, required)
  - `error_chain` (`publicGetRegion.response.403.errors.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicGetRegion.response.403.errors.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicGetRegion.response.403.errors.error_chain.message`; string, required)
    - `error_chain` (`publicGetRegion.response.403.errors.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `result` (`publicGetRegion.response.403.result`; object, optional, nullable)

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

- `messages` (`publicGetRegion.response.404.messages`; array of object, required)
  - `code` (`publicGetRegion.response.404.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicGetRegion.response.404.messages.message`; string, required)
  - `error_chain` (`publicGetRegion.response.404.messages.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicGetRegion.response.404.messages.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicGetRegion.response.404.messages.error_chain.message`; string, required)
    - `error_chain` (`publicGetRegion.response.404.messages.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `success` (`publicGetRegion.response.404.success`; boolean, required)
- `errors` (`publicGetRegion.response.404.errors`; array of object, required)
  - minLength: `1`
  - `code` (`publicGetRegion.response.404.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicGetRegion.response.404.errors.message`; string, required)
  - `error_chain` (`publicGetRegion.response.404.errors.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicGetRegion.response.404.errors.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicGetRegion.response.404.errors.error_chain.message`; string, required)
    - `error_chain` (`publicGetRegion.response.404.errors.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `result` (`publicGetRegion.response.404.result`; object, optional, nullable)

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

- `messages` (`publicGetRegion.response.500.messages`; array of object, required)
  - `code` (`publicGetRegion.response.500.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicGetRegion.response.500.messages.message`; string, required)
  - `error_chain` (`publicGetRegion.response.500.messages.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicGetRegion.response.500.messages.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicGetRegion.response.500.messages.error_chain.message`; string, required)
    - `error_chain` (`publicGetRegion.response.500.messages.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `success` (`publicGetRegion.response.500.success`; boolean, required)
- `errors` (`publicGetRegion.response.500.errors`; array of object, required)
  - minLength: `1`
  - `code` (`publicGetRegion.response.500.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicGetRegion.response.500.errors.message`; string, required)
  - `error_chain` (`publicGetRegion.response.500.errors.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicGetRegion.response.500.errors.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicGetRegion.response.500.errors.error_chain.message`; string, required)
    - `error_chain` (`publicGetRegion.response.500.errors.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `result` (`publicGetRegion.response.500.result`; object, optional, nullable)


Source: https://docs.cf-api-docs.workers.dev/api/dls/regions/methods/get/index.md
