---
title: "Get Account Bad Debt"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Account Bad Debt

Path: API Reference › Accounts › Billing

`GET /accounts/{account_id}/billing/bad-debt`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/billing/bad-debt`

Gets bad debt information for an account, including outstanding invoices and total debt amount.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`account-billing-get-bad-debt.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf accounts billing get-bad-debt
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/billing/bad-debt \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const badDebt = await client.billing.badDebt.get({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(badDebt.already_paid);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
bad_debt = client.billing.bad_debt.get(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(bad_debt.already_paid)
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
  badDebt, err := client.Billing.BadDebt.Get(context.TODO(), billing.BadDebtGetParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", badDebt.AlreadyPaid)
}

```

## Responses

### 200

Get Account Bad Debt response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "already_paid": 0,
    "bad_debt_status": "active",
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
    ],
    "total_debt_amount": 20.99
  },
  "success": true
}
```

- `errors` (`account-billing-get-bad-debt.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-billing-get-bad-debt.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-billing-get-bad-debt.response.200.errors.message`; string, required)
- `messages` (`account-billing-get-bad-debt.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-billing-get-bad-debt.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-billing-get-bad-debt.response.200.messages.message`; string, required)
- `result` (`account-billing-get-bad-debt.response.200.result`; object, required)
  - `already_paid` (`account-billing-get-bad-debt.response.200.result.already_paid`; number, optional) — Amount already paid towards the debt.
    - example: `0`
  - `bad_debt_status` (`account-billing-get-bad-debt.response.200.result.bad_debt_status`; string, optional) — The current bad debt status of the account.
    - example: `"active"`
  - `invoices` (`account-billing-get-bad-debt.response.200.result.invoices`; array of object, optional) — List of outstanding invoices contributing to bad debt.
    - `action` (`account-billing-get-bad-debt.response.200.result.invoices.action`; string, optional) — The billing item action.
      - example: `"subscription"`
    - `amount` (`account-billing-get-bad-debt.response.200.result.invoices.amount`; number, optional) — The amount associated with this billing item.
      - example: `20.99`
    - `amount_to_pay` (`account-billing-get-bad-debt.response.200.result.invoices.amount_to_pay`; number, optional) — The amount remaining to pay.
      - example: `0`
    - `currency` (`account-billing-get-bad-debt.response.200.result.invoices.currency`; string, optional) — The currency of the billing item.
      - example: `"USD"`
    - `description` (`account-billing-get-bad-debt.response.200.result.invoices.description`; string, optional) — The billing item description.
      - example: `"The billing item description"`
    - `external_invoice_id` (`account-billing-get-bad-debt.response.200.result.invoices.external_invoice_id`; string, optional) — The external invoice identifier.
    - `hosted_invoice_url` (`account-billing-get-bad-debt.response.200.result.invoices.hosted_invoice_url`; string, optional) — URL to the hosted invoice.
    - `id` (`account-billing-get-bad-debt.response.200.result.invoices.id`; string, optional) — Billing history item identifier.
      - example: `"b69a9f3492637782896352daae219e7d"`
    - `invoice_id` (`account-billing-get-bad-debt.response.200.result.invoices.invoice_id`; string, optional) — The associated invoice identifier.
    - `occurred_at` (`account-billing-get-bad-debt.response.200.result.invoices.occurred_at`; string, optional) — When the billing event occurred.
      - format: `date-time` · example: `"2014-03-01T12:21:59.3456Z"`
    - `receipt_id` (`account-billing-get-bad-debt.response.200.result.invoices.receipt_id`; string, optional) — The associated receipt identifier.
    - `source` (`account-billing-get-bad-debt.response.200.result.invoices.source`; string, optional) — The source of the billing item.
    - `source_invoice_id` (`account-billing-get-bad-debt.response.200.result.invoices.source_invoice_id`; string, optional) — The source invoice identifier.
    - `status` (`account-billing-get-bad-debt.response.200.result.invoices.status`; string, optional) — The status of the billing item.
    - `type` (`account-billing-get-bad-debt.response.200.result.invoices.type`; string, optional) — The billing item type.
      - example: `"charge"`
  - `total_debt_amount` (`account-billing-get-bad-debt.response.200.result.total_debt_amount`; number, optional) — Total outstanding debt amount.
    - example: `20.99`
- `success` (`account-billing-get-bad-debt.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Get Account Bad Debt response failure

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

- `errors` (`account-billing-get-bad-debt.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-billing-get-bad-debt.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-billing-get-bad-debt.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-billing-get-bad-debt.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/billing/methods/get-bad-debt/index.md
