---
title: "Get invoice history"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get invoice history

Path: API Reference › AI Gateway › Billing

`GET /accounts/{account_id}/ai-gateway/billing/invoice-history`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/billing/invoice-history`

Retrieve a list of past invoices with pagination, optionally filtered by type.

Accepted token permissions (at least one required): `AI Gateway Metadata Read`, `AI Search Index Engine`, `Auto Rag Write Run Engine`, `AI Gateway Write`, `AI Gateway Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-billing-get-invoice-history.path.account_id`; string, required) — Cloudflare account ID.

## Query parameters

- `type` (`aig-billing-get-invoice-history.query.type`; string, optional) — Filter invoice type: auto, manual, or all.
  - one of `"auto"`, `"all"`, `"manual"` · default: `"all"` · example: `"all"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/billing/invoice-history \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.aiGateway.billing.invoiceHistory({ account_id: 'account_id' });

console.log(response.invoices);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.ai_gateway.billing.invoice_history(
    account_id="account_id",
)
print(response.invoices)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/ai_gateway"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.AIGateway.Billing.InvoiceHistory(context.TODO(), ai_gateway.BillingInvoiceHistoryParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Invoices)
}

```

## Responses

### 200

Invoice history retrieved.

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
  "result": {
    "invoices": [
      {
        "amount_due": 5000,
        "amount_paid": 5000,
        "amount_remaining": 0,
        "attempt_count": 0,
        "attempted": true,
        "auto_advance": true,
        "created": 1700000000,
        "created_by": "string",
        "currency": "usd",
        "description": "string",
        "id": "string",
        "invoice_origin": "manual",
        "invoice_pdf": "string",
        "status": "paid"
      }
    ],
    "pagination": {
      "has_more": true,
      "page": 0,
      "per_page": 0,
      "total_count": 0
    }
  },
  "result_info": {
    "has_more": true,
    "page": 0,
    "per_page": 0,
    "total_count": 0
  },
  "success": true
}
```

- `errors` (`aig-billing-get-invoice-history.response.200.errors`; array of object, required)
  - `code` (`aig-billing-get-invoice-history.response.200.errors.code`; number, required)
  - `message` (`aig-billing-get-invoice-history.response.200.errors.message`; string, required)
- `messages` (`aig-billing-get-invoice-history.response.200.messages`; array of object, required)
  - `code` (`aig-billing-get-invoice-history.response.200.messages.code`; number, required)
  - `message` (`aig-billing-get-invoice-history.response.200.messages.message`; string, required)
- `result` (`aig-billing-get-invoice-history.response.200.result`; object, required)
  - `invoices` (`aig-billing-get-invoice-history.response.200.result.invoices`; array of object, required) — Top-up invoices matching `type`, up to 100.
    - `amount_due` (`aig-billing-get-invoice-history.response.200.result.invoices.amount_due`; number, required) — Amount due, in US cents.
      - example: `5000`
    - `amount_paid` (`aig-billing-get-invoice-history.response.200.result.invoices.amount_paid`; number, required) — Amount paid, in US cents.
      - example: `5000`
    - `amount_remaining` (`aig-billing-get-invoice-history.response.200.result.invoices.amount_remaining`; number, required) — Amount still owed, in US cents.
      - example: `0`
    - `currency` (`aig-billing-get-invoice-history.response.200.result.invoices.currency`; string, required) — Lowercase ISO 4217 currency code.
      - example: `"usd"`
    - `attempt_count` (`aig-billing-get-invoice-history.response.200.result.invoices.attempt_count`; number, optional) — Number of payment attempts.
    - `attempted` (`aig-billing-get-invoice-history.response.200.result.invoices.attempted`; boolean, optional) — Whether payment was attempted.
    - `auto_advance` (`aig-billing-get-invoice-history.response.200.result.invoices.auto_advance`; boolean, optional, nullable) — Whether the invoice is finalized and collected without an explicit action. False for top-up invoices, which are charged when the top-up is made.
    - `created` (`aig-billing-get-invoice-history.response.200.result.invoices.created`; number, optional) — When the invoice was created, as a Unix timestamp in seconds.
      - example: `1700000000`
    - `created_by` (`aig-billing-get-invoice-history.response.200.result.invoices.created_by`; string, optional) — What created the invoice. Always `AI_GATEWAY`.
    - `description` (`aig-billing-get-invoice-history.response.200.result.invoices.description`; string, optional, nullable) — Invoice description.
    - `id` (`aig-billing-get-invoice-history.response.200.result.invoices.id`; string, optional, nullable) — Invoice number, as printed on the invoice, rather than an identifier. Null until the invoice is finalized.
    - `invoice_origin` (`aig-billing-get-invoice-history.response.200.result.invoices.invoice_origin`; string, optional) — How the top-up was made: `auto` or `manual`.
      - example: `"manual"`
    - `invoice_pdf` (`aig-billing-get-invoice-history.response.200.result.invoices.invoice_pdf`; string, optional, nullable) — URL of the invoice PDF. Null until the invoice is finalized.
    - `status` (`aig-billing-get-invoice-history.response.200.result.invoices.status`; string, optional, nullable) — Invoice status: `draft`, `open`, `paid`, `uncollectible`, or `void`.
      - example: `"paid"`
  - `pagination` (`aig-billing-get-invoice-history.response.200.result.pagination`; object, required) — Pagination details. Results come in a single page.
    - `has_more` (`aig-billing-get-invoice-history.response.200.result.pagination.has_more`; boolean, required) — Whether more invoices match than returned.
    - `page` (`aig-billing-get-invoice-history.response.200.result.pagination.page`; number, required) — Page number. Always 1.
    - `per_page` (`aig-billing-get-invoice-history.response.200.result.pagination.per_page`; number, required) — Page size.
    - `total_count` (`aig-billing-get-invoice-history.response.200.result.pagination.total_count`; number, required) — Number of matching invoices.
- `success` (`aig-billing-get-invoice-history.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`aig-billing-get-invoice-history.response.200.result_info`; object, optional)
  - `has_more` (`aig-billing-get-invoice-history.response.200.result_info.has_more`; boolean, required)
  - `page` (`aig-billing-get-invoice-history.response.200.result_info.page`; number, required)
  - `per_page` (`aig-billing-get-invoice-history.response.200.result_info.per_page`; number, required)
  - `total_count` (`aig-billing-get-invoice-history.response.200.result_info.total_count`; number, required)

### 400

Bad request.

#### Example

```json
{
  "errors": [
    {
      "action": "contact_support",
      "code": 0,
      "message": "string",
      "reason": "no_default_card"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`aig-billing-get-invoice-history.response.400.errors`; array of object, required)
  - `code` (`aig-billing-get-invoice-history.response.400.errors.code`; number, required)
  - `message` (`aig-billing-get-invoice-history.response.400.errors.message`; string, required)
  - `action` (`aig-billing-get-invoice-history.response.400.errors.action`; string, optional)
    - one of `"contact_support"`, `"contact_bank"`, `"change_payment_method"`, `"update_payment_details"`, `"authenticate"`, `"retry_authentication"`, `"restart_card_setup"`, `"wait"`, `"retry_later"`
  - `reason` (`aig-billing-get-invoice-history.response.400.errors.reason`; string, optional)
    - one of `"no_default_card"`, `"payment_declined"`, `"issuer_declined"`, `"insufficient_funds"`, `"expired_card"`, `"incorrect_cvc"`, `"incorrect_postal_code"`, `"incorrect_address"`, `"incorrect_card_number"`, `"invalid_expiry"`, `"card_limit_exceeded"`, `"card_not_supported"`, `"currency_not_supported"`, `"prepaid_card_not_supported"`, `"payment_method_not_supported"`, `"authentication_required"`, `"authentication_failed"`, `"card_not_3ds_capable"`, `"card_setup_canceled"`, `"card_setup_processing"`, `"card_setup_incomplete"`, `"card_setup_not_started"`, `"payment_temporarily_unavailable"`
- `result` (`aig-billing-get-invoice-history.response.400.result`; object, required, nullable)
- `success` (`aig-billing-get-invoice-history.response.400.success`; boolean, required)
  - one of `false`

### 403

Forbidden.

#### Example

```json
{
  "errors": [
    {
      "action": "contact_support",
      "code": 0,
      "message": "string",
      "reason": "no_default_card"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`aig-billing-get-invoice-history.response.403.errors`; array of object, required)
  - `code` (`aig-billing-get-invoice-history.response.403.errors.code`; number, required)
  - `message` (`aig-billing-get-invoice-history.response.403.errors.message`; string, required)
  - `action` (`aig-billing-get-invoice-history.response.403.errors.action`; string, optional)
    - one of `"contact_support"`, `"contact_bank"`, `"change_payment_method"`, `"update_payment_details"`, `"authenticate"`, `"retry_authentication"`, `"restart_card_setup"`, `"wait"`, `"retry_later"`
  - `reason` (`aig-billing-get-invoice-history.response.403.errors.reason`; string, optional)
    - one of `"no_default_card"`, `"payment_declined"`, `"issuer_declined"`, `"insufficient_funds"`, `"expired_card"`, `"incorrect_cvc"`, `"incorrect_postal_code"`, `"incorrect_address"`, `"incorrect_card_number"`, `"invalid_expiry"`, `"card_limit_exceeded"`, `"card_not_supported"`, `"currency_not_supported"`, `"prepaid_card_not_supported"`, `"payment_method_not_supported"`, `"authentication_required"`, `"authentication_failed"`, `"card_not_3ds_capable"`, `"card_setup_canceled"`, `"card_setup_processing"`, `"card_setup_incomplete"`, `"card_setup_not_started"`, `"payment_temporarily_unavailable"`
- `result` (`aig-billing-get-invoice-history.response.403.result`; object, required, nullable)
- `success` (`aig-billing-get-invoice-history.response.403.success`; boolean, required)
  - one of `false`

### 404

Not found.

#### Example

```json
{
  "errors": [
    {
      "action": "contact_support",
      "code": 0,
      "message": "string",
      "reason": "no_default_card"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`aig-billing-get-invoice-history.response.404.errors`; array of object, required)
  - `code` (`aig-billing-get-invoice-history.response.404.errors.code`; number, required)
  - `message` (`aig-billing-get-invoice-history.response.404.errors.message`; string, required)
  - `action` (`aig-billing-get-invoice-history.response.404.errors.action`; string, optional)
    - one of `"contact_support"`, `"contact_bank"`, `"change_payment_method"`, `"update_payment_details"`, `"authenticate"`, `"retry_authentication"`, `"restart_card_setup"`, `"wait"`, `"retry_later"`
  - `reason` (`aig-billing-get-invoice-history.response.404.errors.reason`; string, optional)
    - one of `"no_default_card"`, `"payment_declined"`, `"issuer_declined"`, `"insufficient_funds"`, `"expired_card"`, `"incorrect_cvc"`, `"incorrect_postal_code"`, `"incorrect_address"`, `"incorrect_card_number"`, `"invalid_expiry"`, `"card_limit_exceeded"`, `"card_not_supported"`, `"currency_not_supported"`, `"prepaid_card_not_supported"`, `"payment_method_not_supported"`, `"authentication_required"`, `"authentication_failed"`, `"card_not_3ds_capable"`, `"card_setup_canceled"`, `"card_setup_processing"`, `"card_setup_incomplete"`, `"card_setup_not_started"`, `"payment_temporarily_unavailable"`
- `result` (`aig-billing-get-invoice-history.response.404.result`; object, required, nullable)
- `success` (`aig-billing-get-invoice-history.response.404.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/billing/methods/invoice-history/index.md
