---
title: "Toggle PDF Invoices"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Toggle PDF Invoices

Path: API Reference › Accounts › Billing

`PATCH /accounts/{account_id}/invoices`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/invoices`

Toggles PDF invoice generation for an account.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`account-billing-toggle-pdf-invoices.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `toggle` (`account-billing-toggle-pdf-invoices.toggle`; boolean, optional) — Whether to enable or disable PDF invoice generation.

## Example request

```json
{
  "toggle": true
}
```

## Code samples

### cf CLI

```cf
cf accounts billing toggle-pdf-invoices
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/invoices \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.accounts.invoices.edit({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(response);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.accounts.invoices.edit(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/accounts"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.Accounts.Invoices.Edit(context.TODO(), accounts.InvoiceEditParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response)
}

```

## Responses

### 200

Toggle PDF Invoices response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {},
  "success": true
}
```

- `errors` (`account-billing-toggle-pdf-invoices.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-billing-toggle-pdf-invoices.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-billing-toggle-pdf-invoices.response.200.errors.message`; string, required)
- `messages` (`account-billing-toggle-pdf-invoices.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-billing-toggle-pdf-invoices.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-billing-toggle-pdf-invoices.response.200.messages.message`; string, required)
- `result` (`account-billing-toggle-pdf-invoices.response.200.result`; any of, required)
  - any of the following: `object`, `string`
- `success` (`account-billing-toggle-pdf-invoices.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Toggle PDF Invoices response failure

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`account-billing-toggle-pdf-invoices.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-billing-toggle-pdf-invoices.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-billing-toggle-pdf-invoices.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-billing-toggle-pdf-invoices.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/billing/methods/toggle-pdf-invoices/index.md
