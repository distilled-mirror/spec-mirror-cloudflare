---
title: "List DLS regions for an account"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List DLS regions for an account

Path: API Reference › DLS › Regions

`GET /accounts/{account_id}/dls/regions`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dls/regions`

List the DLS regions (managed and custom) available to an account.

Accepted token permissions (at least one required): `DLS: Read`, `DLS: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`publicListRegions.path.account_id`; string, required) — Identifier of a Cloudflare account.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `cursor` (`publicListRegions.query.cursor`; string, optional) — Opaque token for cursor-based pagination. Omit for the first page. Pass the value from a previous response to fetch the next page.
- `per_page` (`publicListRegions.query.per_page`; integer, optional)
  - maximum: `100` · minimum: `1` · default: `25`
- `type` (`publicListRegions.query.type`; string, optional) — Filter regions by type. Omit to return all regions.
  - one of `"managed"`, `"custom"`

## Code samples

### cf CLI

```cf
cf dls regions list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dls/regions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const regionListResponse of client.dls.regions.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(regionListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.dls.regions.list(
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
  page, err := client.DLS.Regions.List(context.TODO(), dls.RegionListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List of regions.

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
      "created_on": "2019-08-24T14:15:22Z",
      "id": "string",
      "modified_on": "2019-08-24T14:15:22Z",
      "name": "string",
      "region_key": "string",
      "version": 0,
      "version_created_on": "2019-08-24T14:15:22Z"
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

- `errors` (`publicListRegions.response.200.errors`; array of object, required)
  - `code` (`publicListRegions.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicListRegions.response.200.errors.message`; string, required)
  - `error_chain` (`publicListRegions.response.200.errors.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicListRegions.response.200.errors.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicListRegions.response.200.errors.error_chain.message`; string, required)
    - `error_chain` (`publicListRegions.response.200.errors.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `messages` (`publicListRegions.response.200.messages`; array of object, required)
  - `code` (`publicListRegions.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicListRegions.response.200.messages.message`; string, required)
  - `error_chain` (`publicListRegions.response.200.messages.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicListRegions.response.200.messages.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicListRegions.response.200.messages.error_chain.message`; string, required)
    - `error_chain` (`publicListRegions.response.200.messages.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `result` (`publicListRegions.response.200.result`; array of object, required)
  - `created_on` (`publicListRegions.response.200.result.created_on`; string, required)
    - format: `date-time`
  - `id` (`publicListRegions.response.200.result.id`; string, required)
  - `modified_on` (`publicListRegions.response.200.result.modified_on`; string, required)
    - format: `date-time`
  - `name` (`publicListRegions.response.200.result.name`; string, required)
  - `region_key` (`publicListRegions.response.200.result.region_key`; string, required)
    - maxLength: `128` · minLength: `1` · pattern: `^[a-z0-9_-]+$`
  - `version` (`publicListRegions.response.200.result.version`; integer, required)
  - `version_created_on` (`publicListRegions.response.200.result.version_created_on`; string, required)
    - format: `date-time`
- `result_info` (`publicListRegions.response.200.result_info`; object, required)
  - `count` (`publicListRegions.response.200.result_info.count`; integer, required) — Number of items in the current page.
  - `cursor` (`publicListRegions.response.200.result_info.cursor`; string, required) — Opaque cursor for the next page. Empty string when there are no more results.
  - `per_page` (`publicListRegions.response.200.result_info.per_page`; integer, required) — Maximum number of items per page.
- `success` (`publicListRegions.response.200.success`; boolean, required)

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

- `messages` (`publicListRegions.response.400.messages`; array of object, required)
  - `code` (`publicListRegions.response.400.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicListRegions.response.400.messages.message`; string, required)
  - `error_chain` (`publicListRegions.response.400.messages.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicListRegions.response.400.messages.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicListRegions.response.400.messages.error_chain.message`; string, required)
    - `error_chain` (`publicListRegions.response.400.messages.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `success` (`publicListRegions.response.400.success`; boolean, required)
- `errors` (`publicListRegions.response.400.errors`; array of object, required)
  - minLength: `1`
  - `code` (`publicListRegions.response.400.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicListRegions.response.400.errors.message`; string, required)
  - `error_chain` (`publicListRegions.response.400.errors.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicListRegions.response.400.errors.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicListRegions.response.400.errors.error_chain.message`; string, required)
    - `error_chain` (`publicListRegions.response.400.errors.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `result` (`publicListRegions.response.400.result`; object, optional, nullable)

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

- `messages` (`publicListRegions.response.401.messages`; array of object, required)
  - `code` (`publicListRegions.response.401.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicListRegions.response.401.messages.message`; string, required)
  - `error_chain` (`publicListRegions.response.401.messages.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicListRegions.response.401.messages.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicListRegions.response.401.messages.error_chain.message`; string, required)
    - `error_chain` (`publicListRegions.response.401.messages.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `success` (`publicListRegions.response.401.success`; boolean, required)
- `errors` (`publicListRegions.response.401.errors`; array of object, required)
  - minLength: `1`
  - `code` (`publicListRegions.response.401.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicListRegions.response.401.errors.message`; string, required)
  - `error_chain` (`publicListRegions.response.401.errors.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicListRegions.response.401.errors.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicListRegions.response.401.errors.error_chain.message`; string, required)
    - `error_chain` (`publicListRegions.response.401.errors.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `result` (`publicListRegions.response.401.result`; object, optional, nullable)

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

- `messages` (`publicListRegions.response.403.messages`; array of object, required)
  - `code` (`publicListRegions.response.403.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicListRegions.response.403.messages.message`; string, required)
  - `error_chain` (`publicListRegions.response.403.messages.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicListRegions.response.403.messages.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicListRegions.response.403.messages.error_chain.message`; string, required)
    - `error_chain` (`publicListRegions.response.403.messages.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `success` (`publicListRegions.response.403.success`; boolean, required)
- `errors` (`publicListRegions.response.403.errors`; array of object, required)
  - minLength: `1`
  - `code` (`publicListRegions.response.403.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicListRegions.response.403.errors.message`; string, required)
  - `error_chain` (`publicListRegions.response.403.errors.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicListRegions.response.403.errors.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicListRegions.response.403.errors.error_chain.message`; string, required)
    - `error_chain` (`publicListRegions.response.403.errors.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `result` (`publicListRegions.response.403.result`; object, optional, nullable)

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

- `messages` (`publicListRegions.response.500.messages`; array of object, required)
  - `code` (`publicListRegions.response.500.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicListRegions.response.500.messages.message`; string, required)
  - `error_chain` (`publicListRegions.response.500.messages.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicListRegions.response.500.messages.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicListRegions.response.500.messages.error_chain.message`; string, required)
    - `error_chain` (`publicListRegions.response.500.messages.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `success` (`publicListRegions.response.500.success`; boolean, required)
- `errors` (`publicListRegions.response.500.errors`; array of object, required)
  - minLength: `1`
  - `code` (`publicListRegions.response.500.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`publicListRegions.response.500.errors.message`; string, required)
  - `error_chain` (`publicListRegions.response.500.errors.error_chain`; array of object, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
    - `code` (`publicListRegions.response.500.errors.error_chain.code`; integer, required)
      - minimum: `1000`
    - `message` (`publicListRegions.response.500.errors.error_chain.message`; string, required)
    - `error_chain` (`publicListRegions.response.500.errors.error_chain.error_chain`; array of dls\_coded\_message, optional) — Optional upstream error context for APIv4 errors that wrap downstream service failures.
- `result` (`publicListRegions.response.500.result`; object, optional, nullable)


Source: https://docs.cf-api-docs.workers.dev/api/dls/regions/methods/list/index.md
