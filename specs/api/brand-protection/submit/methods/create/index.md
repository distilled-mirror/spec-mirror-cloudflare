---
title: "Create new URL submissions"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create new URL submissions

> **Deprecated.**

Path: API Reference › Brand Protection › Submit

`POST /accounts/{account_id}/brand-protection/submit`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/brand-protection/submit`

Return new URL submissions.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Intel Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`postAccountsAccountIdBrandProtectionSubmit.path.account_id`; string, required)
  - minLength: `1`

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/brand-protection/submit \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.brandProtection.submit({ account_id: 'x' });

console.log(response.skipped_urls);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.brand_protection.submit(
    account_id="x",
)
print(response.skipped_urls)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/brand_protection"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.BrandProtection.Submit(context.TODO(), brand_protection.BrandProtectionSubmitParams{
    AccountID: cloudflare.F("x"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.SkippedURLs)
}

```

## Responses

### 201

Created.

#### Example

```json
{
  "skipped_urls": [
    {
      "property1": {},
      "property2": {}
    }
  ],
  "submitted_urls": [
    {
      "property1": {},
      "property2": {}
    }
  ]
}
```

- `skipped_urls` (`postAccountsAccountIdBrandProtectionSubmit.response.201.skipped_urls`; array of map\<object\>, optional)
- `submitted_urls` (`postAccountsAccountIdBrandProtectionSubmit.response.201.submitted_urls`; array of map\<object\>, optional)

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

- `code` (`postAccountsAccountIdBrandProtectionSubmit.response.400.code`; integer, optional) — Error code.
- `errors` (`postAccountsAccountIdBrandProtectionSubmit.response.400.errors`; map of object, optional) — Errors.
- `message` (`postAccountsAccountIdBrandProtectionSubmit.response.400.message`; string, optional) — Error message.
- `status` (`postAccountsAccountIdBrandProtectionSubmit.response.400.status`; string, optional) — Error name.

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

- `code` (`postAccountsAccountIdBrandProtectionSubmit.response.403.code`; integer, optional) — Error code.
- `errors` (`postAccountsAccountIdBrandProtectionSubmit.response.403.errors`; map of object, optional) — Errors.
- `message` (`postAccountsAccountIdBrandProtectionSubmit.response.403.message`; string, optional) — Error message.
- `status` (`postAccountsAccountIdBrandProtectionSubmit.response.403.status`; string, optional) — Error name.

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

- `code` (`postAccountsAccountIdBrandProtectionSubmit.response.404.code`; integer, optional) — Error code.
- `errors` (`postAccountsAccountIdBrandProtectionSubmit.response.404.errors`; map of object, optional) — Errors.
- `message` (`postAccountsAccountIdBrandProtectionSubmit.response.404.message`; string, optional) — Error message.
- `status` (`postAccountsAccountIdBrandProtectionSubmit.response.404.status`; string, optional) — Error name.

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

- `code` (`postAccountsAccountIdBrandProtectionSubmit.response.429.code`; integer, optional) — Error code.
- `errors` (`postAccountsAccountIdBrandProtectionSubmit.response.429.errors`; map of object, optional) — Errors.
- `message` (`postAccountsAccountIdBrandProtectionSubmit.response.429.message`; string, optional) — Error message.
- `status` (`postAccountsAccountIdBrandProtectionSubmit.response.429.status`; string, optional) — Error name.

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

- `code` (`postAccountsAccountIdBrandProtectionSubmit.response.500.code`; integer, optional) — Error code.
- `errors` (`postAccountsAccountIdBrandProtectionSubmit.response.500.errors`; map of object, optional) — Errors.
- `message` (`postAccountsAccountIdBrandProtectionSubmit.response.500.message`; string, optional) — Error message.
- `status` (`postAccountsAccountIdBrandProtectionSubmit.response.500.status`; string, optional) — Error name.


Source: https://docs.cf-api-docs.workers.dev/api/brand-protection/submit/methods/create/index.md
