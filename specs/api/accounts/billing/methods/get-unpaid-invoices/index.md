---
title: "Get Unpaid Invoices"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Unpaid Invoices

Path: API Reference › Accounts › Billing

`GET /accounts/{account_id}/billing/unpaid-invoice`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/billing/unpaid-invoice`

Gets unpaid invoice information for an account.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`account-billing-get-unpaid-invoices.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf accounts billing get-unpaid-invoices
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/billing/unpaid-invoice \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const unpaidInvoice = await client.billing.unpaidInvoice.get({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(unpaidInvoice.invoices);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
unpaid_invoice = client.billing.unpaid_invoice.get(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(unpaid_invoice.invoices)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/billing"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  unpaidInvoice, err := client.Billing.UnpaidInvoice.Get(context.TODO(), billing.UnpaidInvoiceGetParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", unpaidInvoice.Invoices)
}

```

## Responses

### 200

Get Unpaid Invoices response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "invoices": [
      {
        "action": "subscription",
        "amount": 20.99,
        "amount_to_pay": 0,
        "currency": "USD",
        "description": "The billing item description",
        "external_invoice_id": "string",
        "hosted_invoice_url": "string",
        "id": "b69a9f3492637782896352daae219e7d",
        "invoice_id": "string",
        "occurred_at": "2014-03-01T12:21:59.3456Z",
        "receipt_id": "string",
        "source": "string",
        "source_invoice_id": "string",
        "status": "string",
        "type": "charge"
      }
    ]
  },
  "success": true
}
```

- `errors` (`account-billing-get-unpaid-invoices.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-billing-get-unpaid-invoices.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-billing-get-unpaid-invoices.response.200.errors.message`; string, required)
- `messages` (`account-billing-get-unpaid-invoices.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-billing-get-unpaid-invoices.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-billing-get-unpaid-invoices.response.200.messages.message`; string, required)
- `result` (`account-billing-get-unpaid-invoices.response.200.result`; object, required)
  - `invoices` (`account-billing-get-unpaid-invoices.response.200.result.invoices`; array of object, optional) — List of unpaid invoices.
    - `action` (`account-billing-get-unpaid-invoices.response.200.result.invoices.action`; string, optional) — The billing item action.
      - example: `"subscription"`
    - `amount` (`account-billing-get-unpaid-invoices.response.200.result.invoices.amount`; number, optional) — The amount associated with this billing item.
      - example: `20.99`
    - `amount_to_pay` (`account-billing-get-unpaid-invoices.response.200.result.invoices.amount_to_pay`; number, optional) — The amount remaining to pay.
      - example: `0`
    - `currency` (`account-billing-get-unpaid-invoices.response.200.result.invoices.currency`; string, optional) — The currency of the billing item.
      - example: `"USD"`
    - `description` (`account-billing-get-unpaid-invoices.response.200.result.invoices.description`; string, optional) — The billing item description.
      - example: `"The billing item description"`
    - `external_invoice_id` (`account-billing-get-unpaid-invoices.response.200.result.invoices.external_invoice_id`; string, optional) — The external invoice identifier.
    - `hosted_invoice_url` (`account-billing-get-unpaid-invoices.response.200.result.invoices.hosted_invoice_url`; string, optional) — URL to the hosted invoice.
    - `id` (`account-billing-get-unpaid-invoices.response.200.result.invoices.id`; string, optional) — Billing history item identifier.
      - example: `"b69a9f3492637782896352daae219e7d"`
    - `invoice_id` (`account-billing-get-unpaid-invoices.response.200.result.invoices.invoice_id`; string, optional) — The associated invoice identifier.
    - `occurred_at` (`account-billing-get-unpaid-invoices.response.200.result.invoices.occurred_at`; string, optional) — When the billing event occurred.
      - format: `date-time` · example: `"2014-03-01T12:21:59.3456Z"`
    - `receipt_id` (`account-billing-get-unpaid-invoices.response.200.result.invoices.receipt_id`; string, optional) — The associated receipt identifier.
    - `source` (`account-billing-get-unpaid-invoices.response.200.result.invoices.source`; string, optional) — The source of the billing item.
    - `source_invoice_id` (`account-billing-get-unpaid-invoices.response.200.result.invoices.source_invoice_id`; string, optional) — The source invoice identifier.
    - `status` (`account-billing-get-unpaid-invoices.response.200.result.invoices.status`; string, optional) — The status of the billing item.
    - `type` (`account-billing-get-unpaid-invoices.response.200.result.invoices.type`; string, optional) — The billing item type.
      - example: `"charge"`
- `success` (`account-billing-get-unpaid-invoices.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Get Unpaid Invoices response failure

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

- `errors` (`account-billing-get-unpaid-invoices.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-billing-get-unpaid-invoices.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-billing-get-unpaid-invoices.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-billing-get-unpaid-invoices.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/billing/methods/get-unpaid-invoices/index.md
