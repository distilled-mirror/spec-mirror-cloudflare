---
title: "Disable Basin Catalog"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Disable Basin Catalog

Path: API Reference › Basin Catalog

`POST /accounts/{account_id}/basin-catalog/{bucket_name}/disable`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/basin-catalog/{bucket_name}/disable`

Disable an R2 bucket as a catalog. This operation deactivates the catalog
but preserves existing metadata and data files. The catalog can be
re-enabled later.

Accepted token permissions (at least one required): `Workers R2 Data Catalog Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`basin-disable-catalog.path.account_id`; string, required) — Identifies the account.
  - pattern: `^[a-fA-F0-9]{32}$` · example: `"0123456789abcdef0123456789abcdef"`
- `bucket_name` (`basin-disable-catalog.path.bucket_name`; string, required) — Specifies the R2 bucket name to disable as catalog.
  - maxLength: `63` · minLength: `3` · pattern: `^[a-z0-9]([a-z0-9\-]*[a-z0-9])?$` · example: `"my-data-bucket"`

## Code samples

### cf CLI

```cf
cf basin-catalog disable <bucket-name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/basin-catalog/$BUCKET_NAME/disable \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

await client.basinCatalog.disable('my-data-bucket', {
  account_id: '0123456789abcdef0123456789abcdef',
});
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
client.basin_catalog.disable(
    bucket_name="my-data-bucket",
    account_id="0123456789abcdef0123456789abcdef",
)
```

### Go

```go
package main

import (
  "context"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/basin_catalog"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  err := client.BasinCatalog.Disable(
    context.TODO(),
    "my-data-bucket",
    basin_catalog.BasinCatalogDisableParams{
      AccountID: cloudflare.F("0123456789abcdef0123456789abcdef"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
}

```

## Responses

### 204

Catalog disabled successfully.

### 400

Bad request.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {}
  ],
  "success": false
}
```

- `errors` (`basin-disable-catalog.response.400.errors`; array of object, optional)
  - `code` (`basin-disable-catalog.response.400.errors.code`; integer, optional)
  - `message` (`basin-disable-catalog.response.400.errors.message`; string, optional)
- `messages` (`basin-disable-catalog.response.400.messages`; array of object, optional)
- `success` (`basin-disable-catalog.response.400.success`; boolean, optional)
  - one of `false`

### 401

Authentication failed.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {}
  ],
  "success": false
}
```

- `errors` (`basin-disable-catalog.response.401.errors`; array of object, optional)
  - `code` (`basin-disable-catalog.response.401.errors.code`; integer, optional)
  - `message` (`basin-disable-catalog.response.401.errors.message`; string, optional)
- `messages` (`basin-disable-catalog.response.401.messages`; array of object, optional)
- `success` (`basin-disable-catalog.response.401.success`; boolean, optional)
  - one of `false`

### 403

Forbidden.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {}
  ],
  "success": false
}
```

- `errors` (`basin-disable-catalog.response.403.errors`; array of object, optional)
  - `code` (`basin-disable-catalog.response.403.errors.code`; integer, optional)
  - `message` (`basin-disable-catalog.response.403.errors.message`; string, optional)
- `messages` (`basin-disable-catalog.response.403.messages`; array of object, optional)
- `success` (`basin-disable-catalog.response.403.success`; boolean, optional)
  - one of `false`

### 404

Catalog not found.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {}
  ],
  "success": false
}
```

- `errors` (`basin-disable-catalog.response.404.errors`; array of object, optional)
  - `code` (`basin-disable-catalog.response.404.errors.code`; integer, optional)
  - `message` (`basin-disable-catalog.response.404.errors.message`; string, optional)
- `messages` (`basin-disable-catalog.response.404.messages`; array of object, optional)
- `success` (`basin-disable-catalog.response.404.success`; boolean, optional)
  - one of `false`

### 500

Internal server error.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {}
  ],
  "success": false
}
```

- `errors` (`basin-disable-catalog.response.500.errors`; array of object, optional)
  - `code` (`basin-disable-catalog.response.500.errors.code`; integer, optional)
  - `message` (`basin-disable-catalog.response.500.errors.message`; string, optional)
- `messages` (`basin-disable-catalog.response.500.messages`; array of object, optional)
- `success` (`basin-disable-catalog.response.500.success`; boolean, optional)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/basin-catalog/methods/disable/index.md
