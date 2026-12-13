---
title: "Delete saved string queries by ID"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete saved string queries by ID

> **Deprecated.**

Path: API Reference › Brand Protection › Queries

`DELETE /accounts/{account_id}/brand-protection/queries`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/brand-protection/queries`

Return a success message after deleting saved string queries by ID.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Intel Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`deleteAccountsAccountIdBrandProtectionQueries.path.account_id`; string, required)
  - minLength: `1`

## Query parameters

- `id` (`deleteAccountsAccountIdBrandProtectionQueries.query.id`; string, optional)
- `tag` (`deleteAccountsAccountIdBrandProtectionQueries.query.tag`; string, optional)
- `scan` (`deleteAccountsAccountIdBrandProtectionQueries.query.scan`; boolean, optional)

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/brand-protection/queries \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

await client.brandProtection.queries.delete({ account_id: 'x' });
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
client.brand_protection.queries.delete(
    account_id="x",
)
```

### Go

```go
package main

import (
  "context"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/brand_protection"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  err := client.BrandProtection.Queries.Delete(context.TODO(), brand_protection.QueryDeleteParams{
    AccountID: cloudflare.F("x"),
  })
  if err != nil {
    panic(err.Error())
  }
}

```

## Responses

### 204

No Content.

### 400

Bad request.

#### Example

```json
{
  "code": 0,
  "errors": {
    "property1": {},
    "property2": {}
  },
  "message": "string",
  "status": "string"
}
```

- `code` (`deleteAccountsAccountIdBrandProtectionQueries.response.400.code`; integer, optional) — Error code.
- `errors` (`deleteAccountsAccountIdBrandProtectionQueries.response.400.errors`; map of object, optional) — Errors.
- `message` (`deleteAccountsAccountIdBrandProtectionQueries.response.400.message`; string, optional) — Error message.
- `status` (`deleteAccountsAccountIdBrandProtectionQueries.response.400.status`; string, optional) — Error name.

### 403

Forbidden.

#### Example

```json
{
  "code": 0,
  "errors": {
    "property1": {},
    "property2": {}
  },
  "message": "string",
  "status": "string"
}
```

- `code` (`deleteAccountsAccountIdBrandProtectionQueries.response.403.code`; integer, optional) — Error code.
- `errors` (`deleteAccountsAccountIdBrandProtectionQueries.response.403.errors`; map of object, optional) — Errors.
- `message` (`deleteAccountsAccountIdBrandProtectionQueries.response.403.message`; string, optional) — Error message.
- `status` (`deleteAccountsAccountIdBrandProtectionQueries.response.403.status`; string, optional) — Error name.

### 404

Resource not found.

#### Example

```json
{
  "code": 0,
  "errors": {
    "property1": {},
    "property2": {}
  },
  "message": "string",
  "status": "string"
}
```

- `code` (`deleteAccountsAccountIdBrandProtectionQueries.response.404.code`; integer, optional) — Error code.
- `errors` (`deleteAccountsAccountIdBrandProtectionQueries.response.404.errors`; map of object, optional) — Errors.
- `message` (`deleteAccountsAccountIdBrandProtectionQueries.response.404.message`; string, optional) — Error message.
- `status` (`deleteAccountsAccountIdBrandProtectionQueries.response.404.status`; string, optional) — Error name.

### 422

Unprocessable Content.

#### Example

```json
{
  "code": 0,
  "errors": {
    "property1": {},
    "property2": {}
  },
  "message": "string",
  "status": "string"
}
```

- `code` (`deleteAccountsAccountIdBrandProtectionQueries.response.422.code`; integer, optional) — Error code.
- `errors` (`deleteAccountsAccountIdBrandProtectionQueries.response.422.errors`; map of object, optional) — Errors.
- `message` (`deleteAccountsAccountIdBrandProtectionQueries.response.422.message`; string, optional) — Error message.
- `status` (`deleteAccountsAccountIdBrandProtectionQueries.response.422.status`; string, optional) — Error name.

### 429

Rate limit exceeded.

#### Example

```json
{
  "code": 0,
  "errors": {
    "property1": {},
    "property2": {}
  },
  "message": "string",
  "status": "string"
}
```

- `code` (`deleteAccountsAccountIdBrandProtectionQueries.response.429.code`; integer, optional) — Error code.
- `errors` (`deleteAccountsAccountIdBrandProtectionQueries.response.429.errors`; map of object, optional) — Errors.
- `message` (`deleteAccountsAccountIdBrandProtectionQueries.response.429.message`; string, optional) — Error message.
- `status` (`deleteAccountsAccountIdBrandProtectionQueries.response.429.status`; string, optional) — Error name.

### 500

Default error response.

#### Example

```json
{
  "code": 0,
  "errors": {
    "property1": {},
    "property2": {}
  },
  "message": "string",
  "status": "string"
}
```

- `code` (`deleteAccountsAccountIdBrandProtectionQueries.response.500.code`; integer, optional) — Error code.
- `errors` (`deleteAccountsAccountIdBrandProtectionQueries.response.500.errors`; map of object, optional) — Errors.
- `message` (`deleteAccountsAccountIdBrandProtectionQueries.response.500.message`; string, optional) — Error message.
- `status` (`deleteAccountsAccountIdBrandProtectionQueries.response.500.status`; string, optional) — Error name.

### 503

Saved query deletion could not be confirmed.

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
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": [],
  "success": false
}
```

- `errors` (`deleteAccountsAccountIdBrandProtectionQueries.response.503.errors`; array of object, required)
  - `code` (`deleteAccountsAccountIdBrandProtectionQueries.response.503.errors.code`; integer, required)
  - `message` (`deleteAccountsAccountIdBrandProtectionQueries.response.503.errors.message`; string, required)
- `messages` (`deleteAccountsAccountIdBrandProtectionQueries.response.503.messages`; array of object, required)
  - `code` (`deleteAccountsAccountIdBrandProtectionQueries.response.503.messages.code`; integer, required)
  - `message` (`deleteAccountsAccountIdBrandProtectionQueries.response.503.messages.message`; string, required)
- `result` (`deleteAccountsAccountIdBrandProtectionQueries.response.503.result`; array of object, required)
- `success` (`deleteAccountsAccountIdBrandProtectionQueries.response.503.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/brand-protection/queries/methods/delete/index.md
