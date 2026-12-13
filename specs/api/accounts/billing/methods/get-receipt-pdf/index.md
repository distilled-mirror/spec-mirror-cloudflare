---
title: "Get Receipt PDF"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Receipt PDF

Path: API Reference › Accounts › Billing

`GET /accounts/{account_id}/receipts/{receipt_id}/pdf`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/receipts/{receipt_id}/pdf`

Downloads a receipt as a PDF document.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`account-billing-get-receipt-pdf.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `receipt_id` (`account-billing-get-receipt-pdf.path.receipt_id`; string, required) — Receipt identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `doctype` (`account-billing-get-receipt-pdf.query.doctype`; string, optional) — The document type to generate.

## Code samples

### cf CLI

```cf
cf accounts billing get-receipt-pdf <receipt-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/receipts/$RECEIPT_ID/pdf \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.accounts.receipts.pdf('023e105f4ecef8ad9ca31a8372d0c353', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(response);

const content = await response.blob();
console.log(content);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.accounts.receipts.pdf(
    receipt_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response)
content = response.read()
print(content)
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
  response, err := client.Accounts.Receipts.PDF(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    accounts.ReceiptPDFParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response)
}

```

## Responses

### 200

Receipt PDF document

#### Example

```text
string
```

#### Body (application/pdf)

Type: `string`

- format: `binary`

### 4XX

Get Receipt PDF response failure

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

- `errors` (`account-billing-get-receipt-pdf.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-billing-get-receipt-pdf.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-billing-get-receipt-pdf.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-billing-get-receipt-pdf.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/billing/methods/get-receipt-pdf/index.md
