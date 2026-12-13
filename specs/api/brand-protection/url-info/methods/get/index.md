---
title: "Read submitted URLs by ID"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Read submitted URLs by ID

> **Deprecated.**

Path: API Reference › Brand Protection › URL Info

`GET /accounts/{account_id}/brand-protection/url-info`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/brand-protection/url-info`

Return submitted URLs based on ID.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`, `Intel Write`, `Intel Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`getAccountsAccountIdBrandProtectionUrlInfo.path.account_id`; string, required)
  - minLength: `1`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/brand-protection/url-info \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const brandProtectionURLInfoResponse of client.brandProtection.urlInfo({
  account_id: 'x',
})) {
  console.log(brandProtectionURLInfoResponse);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.brand_protection.url_info(
    account_id="x",
)
page = page.result[0]
print(page)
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
  page, err := client.BrandProtection.URLInfo(context.TODO(), brand_protection.BrandProtectionURLInfoParams{
    AccountID: cloudflare.F("x"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

OK.

#### Example

```json
{
  "result": [
    {
      "property1": {},
      "property2": {}
    }
  ]
}
```

- `result` (`getAccountsAccountIdBrandProtectionUrlInfo.response.200.result`; array of map\<object\>, optional)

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

- `code` (`getAccountsAccountIdBrandProtectionUrlInfo.response.400.code`; integer, optional) — Error code.
- `errors` (`getAccountsAccountIdBrandProtectionUrlInfo.response.400.errors`; map of object, optional) — Errors.
- `message` (`getAccountsAccountIdBrandProtectionUrlInfo.response.400.message`; string, optional) — Error message.
- `status` (`getAccountsAccountIdBrandProtectionUrlInfo.response.400.status`; string, optional) — Error name.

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

- `code` (`getAccountsAccountIdBrandProtectionUrlInfo.response.403.code`; integer, optional) — Error code.
- `errors` (`getAccountsAccountIdBrandProtectionUrlInfo.response.403.errors`; map of object, optional) — Errors.
- `message` (`getAccountsAccountIdBrandProtectionUrlInfo.response.403.message`; string, optional) — Error message.
- `status` (`getAccountsAccountIdBrandProtectionUrlInfo.response.403.status`; string, optional) — Error name.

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

- `code` (`getAccountsAccountIdBrandProtectionUrlInfo.response.404.code`; integer, optional) — Error code.
- `errors` (`getAccountsAccountIdBrandProtectionUrlInfo.response.404.errors`; map of object, optional) — Errors.
- `message` (`getAccountsAccountIdBrandProtectionUrlInfo.response.404.message`; string, optional) — Error message.
- `status` (`getAccountsAccountIdBrandProtectionUrlInfo.response.404.status`; string, optional) — Error name.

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

- `code` (`getAccountsAccountIdBrandProtectionUrlInfo.response.429.code`; integer, optional) — Error code.
- `errors` (`getAccountsAccountIdBrandProtectionUrlInfo.response.429.errors`; map of object, optional) — Errors.
- `message` (`getAccountsAccountIdBrandProtectionUrlInfo.response.429.message`; string, optional) — Error message.
- `status` (`getAccountsAccountIdBrandProtectionUrlInfo.response.429.status`; string, optional) — Error name.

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

- `code` (`getAccountsAccountIdBrandProtectionUrlInfo.response.500.code`; integer, optional) — Error code.
- `errors` (`getAccountsAccountIdBrandProtectionUrlInfo.response.500.errors`; map of object, optional) — Errors.
- `message` (`getAccountsAccountIdBrandProtectionUrlInfo.response.500.message`; string, optional) — Error message.
- `status` (`getAccountsAccountIdBrandProtectionUrlInfo.response.500.status`; string, optional) — Error name.


Source: https://docs.cf-api-docs.workers.dev/api/brand-protection/url-info/methods/get/index.md
