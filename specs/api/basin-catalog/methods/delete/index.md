---
title: "Delete Basin Catalog metadata"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Basin Catalog metadata

Path: API Reference › Basin Catalog

`POST /accounts/{account_id}/basin-catalog/{bucket_name}/delete`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/basin-catalog/{bucket_name}/delete`

Removes the catalog from the control plane without deleting R2 bucket objects.
Set force=true to remove catalog namespaces, tables, views, and maintenance
metadata. Force deletion is limited to a configured catalog object count.

Accepted token permissions (at least one required): `Workers R2 Data Catalog Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`basin-delete-catalog.path.account_id`; string, required) — Use this to identify the account.
  - pattern: `^[a-fA-F0-9]{32}$` · example: `"0123456789abcdef0123456789abcdef"`
- `bucket_name` (`basin-delete-catalog.path.bucket_name`; string, required) — Specifies the R2 bucket name.
  - maxLength: `63` · minLength: `3` · pattern: `^[a-z0-9]([a-z0-9\-]*[a-z0-9])?$` · example: `"my-data-bucket"`

## Query parameters

- `force` (`basin-delete-catalog.query.force`; boolean, optional) — Remove child metadata before deleting the catalog.
  - default: `false`

## Code samples

### cf CLI

```cf
cf basin-catalog delete <bucket-name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/basin-catalog/$BUCKET_NAME/delete \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

await client.basinCatalog.delete('my-data-bucket', {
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
client.basin_catalog.delete(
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
  err := client.BasinCatalog.Delete(
    context.TODO(),
    "my-data-bucket",
    basin_catalog.BasinCatalogDeleteParams{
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

Catalog metadata deleted successfully.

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

- `errors` (`basin-delete-catalog.response.400.errors`; array of object, optional)
  - `code` (`basin-delete-catalog.response.400.errors.code`; integer, optional)
  - `message` (`basin-delete-catalog.response.400.errors.message`; string, optional)
- `messages` (`basin-delete-catalog.response.400.messages`; array of object, optional)
- `success` (`basin-delete-catalog.response.400.success`; boolean, optional)
  - one of `false`

### 401

Authentication failed.

### 404

Catalog not found.

### 409

Catalog is non-empty, has unfinished work, is protected, or exceeds the force-delete limit.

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

- `errors` (`basin-delete-catalog.response.409.errors`; array of object, optional)
  - `code` (`basin-delete-catalog.response.409.errors.code`; integer, optional)
  - `message` (`basin-delete-catalog.response.409.errors.message`; string, optional)
- `messages` (`basin-delete-catalog.response.409.messages`; array of object, optional)
- `success` (`basin-delete-catalog.response.409.success`; boolean, optional)
  - one of `false`

### 500

Internal server error.


Source: https://docs.cf-api-docs.workers.dev/api/basin-catalog/methods/delete/index.md
