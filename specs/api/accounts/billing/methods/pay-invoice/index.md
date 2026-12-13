---
title: "Pay Invoice"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Pay Invoice

Path: API Reference › Accounts › Billing

`POST /accounts/{account_id}/pay-invoice`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/pay-invoice`

Pays an outstanding invoice for an account. Returns a Stripe client secret when Strong Customer Authentication (SCA) is required to complete the payment.

Accepted token permissions (at least one required): `Billing Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`account-billing-pay-invoice.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `invoice_id` (`account-billing-pay-invoice.invoice_id`; string, optional) — The identifier of the invoice to pay.
- `payment_method_id` (`account-billing-pay-invoice.payment_method_id`; string, optional) — The payment method to use. If omitted, the default payment method is used.
- `validate_payment_method` (`account-billing-pay-invoice.validate_payment_method`; boolean, optional) — Whether to validate the payment method before processing.

## Example request

```json
{
  "invoice_id": "string",
  "payment_method_id": "string",
  "validate_payment_method": true
}
```

## Code samples

### cf CLI

```cf
cf accounts billing pay-invoice
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/pay-invoice \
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

const payInvoice = await client.accounts.payInvoice.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(payInvoice.client_secret);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
pay_invoice = client.accounts.pay_invoice.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(pay_invoice.client_secret)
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
  payInvoice, err := client.Accounts.PayInvoice.New(context.TODO(), accounts.PayInvoiceNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", payInvoice.ClientSecret)
}

```

## Responses

### 200

Pay Invoice response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "client_secret": "string"
  },
  "success": true
}
```

- `errors` (`account-billing-pay-invoice.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-billing-pay-invoice.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-billing-pay-invoice.response.200.errors.message`; string, required)
- `messages` (`account-billing-pay-invoice.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-billing-pay-invoice.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-billing-pay-invoice.response.200.messages.message`; string, required)
- `result` (`account-billing-pay-invoice.response.200.result`; object, required)
  - `client_secret` (`account-billing-pay-invoice.response.200.result.client_secret`; string, optional) — The Stripe client secret for frontend payment confirmation.
- `success` (`account-billing-pay-invoice.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Pay Invoice response failure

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

- `errors` (`account-billing-pay-invoice.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-billing-pay-invoice.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-billing-pay-invoice.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-billing-pay-invoice.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/billing/methods/pay-invoice/index.md
