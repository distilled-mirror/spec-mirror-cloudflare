---
title: "Get invoice preview"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get invoice preview

Path: API Reference › AI Gateway › Billing

`GET /accounts/{account_id}/ai-gateway/billing/invoice-preview`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/billing/invoice-preview`

Retrieve a preview of the upcoming invoice including line items and tax.

Accepted token permissions (at least one required): `AI Gateway Metadata Read`, `AI Search Index Engine`, `Auto Rag Write Run Engine`, `AI Gateway Write`, `AI Gateway Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-billing-get-invoice-preview.path.account_id`; string, required) — Cloudflare account ID.

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/billing/invoice-preview \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.aiGateway.billing.invoicePreview({ account_id: 'account_id' });

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.ai_gateway.billing.invoice_preview(
    account_id="account_id",
)
print(response.id)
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
  response, err := client.AIGateway.Billing.InvoicePreview(context.TODO(), ai_gateway.BillingInvoicePreviewParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ID)
}

```

## Responses

### 200

Invoice preview retrieved.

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
    "amount_due": 1250,
    "amount_paid": 0,
    "amount_remaining": 1250,
    "currency": "usd",
    "id": "string",
    "invoice_lines": [
      {
        "amount": 1250,
        "currency": "usd",
        "description": "string",
        "period": {
          "end": 1702592000,
          "start": 1700000000
        },
        "pretax_credit_amounts": [
          {
            "amount": 500,
            "credit_balance_transaction": "string",
            "discount": "string",
            "type": "credit_balance_transaction"
          }
        ],
        "pricing": {
          "unit_amount_decimal": "string"
        },
        "quantity": 0
      }
    ],
    "period_end": 1702592000,
    "period_start": 1700000000,
    "status": "draft"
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

- `errors` (`aig-billing-get-invoice-preview.response.200.errors`; array of object, required)
  - `code` (`aig-billing-get-invoice-preview.response.200.errors.code`; number, required)
  - `message` (`aig-billing-get-invoice-preview.response.200.errors.message`; string, required)
- `messages` (`aig-billing-get-invoice-preview.response.200.messages`; array of object, required)
  - `code` (`aig-billing-get-invoice-preview.response.200.messages.code`; number, required)
  - `message` (`aig-billing-get-invoice-preview.response.200.messages.message`; string, required)
- `result` (`aig-billing-get-invoice-preview.response.200.result`; object, required)
  - `amount_due` (`aig-billing-get-invoice-preview.response.200.result.amount_due`; number, required) — Amount due, in US cents.
    - example: `1250`
  - `amount_paid` (`aig-billing-get-invoice-preview.response.200.result.amount_paid`; number, required) — Amount paid, in US cents.
    - example: `0`
  - `amount_remaining` (`aig-billing-get-invoice-preview.response.200.result.amount_remaining`; number, required) — Amount still owed, in US cents.
    - example: `1250`
  - `currency` (`aig-billing-get-invoice-preview.response.200.result.currency`; string, required) — Lowercase ISO 4217 currency code.
    - example: `"usd"`
  - `id` (`aig-billing-get-invoice-preview.response.200.result.id`; string, required) — Invoice number, as printed on the invoice, rather than an identifier. Empty until the invoice is finalized.
  - `invoice_lines` (`aig-billing-get-invoice-preview.response.200.result.invoice_lines`; array of object, required) — Invoice line items.
    - `amount` (`aig-billing-get-invoice-preview.response.200.result.invoice_lines.amount`; number, required) — Line item amount, in US cents.
      - example: `1250`
    - `currency` (`aig-billing-get-invoice-preview.response.200.result.invoice_lines.currency`; string, required) — Lowercase ISO 4217 currency code.
      - example: `"usd"`
    - `description` (`aig-billing-get-invoice-preview.response.200.result.invoice_lines.description`; string, required, nullable) — Line item description.
    - `period` (`aig-billing-get-invoice-preview.response.200.result.invoice_lines.period`; object, required) — Period the line item covers.
      - `end` (`aig-billing-get-invoice-preview.response.200.result.invoice_lines.period.end`; number, required) — End of the period, as a Unix timestamp in seconds.
        - example: `1702592000`
      - `start` (`aig-billing-get-invoice-preview.response.200.result.invoice_lines.period.start`; number, required) — Start of the period, as a Unix timestamp in seconds.
        - example: `1700000000`
    - `pricing` (`aig-billing-get-invoice-preview.response.200.result.invoice_lines.pricing`; object, required) — Line item pricing.
      - `unit_amount_decimal` (`aig-billing-get-invoice-preview.response.200.result.invoice_lines.pricing.unit_amount_decimal`; string, required, nullable) — Unit price in US cents, as a decimal string.
    - `quantity` (`aig-billing-get-invoice-preview.response.200.result.invoice_lines.quantity`; number, required) — Quantity billed.
    - `pretax_credit_amounts` (`aig-billing-get-invoice-preview.response.200.result.invoice_lines.pretax_credit_amounts`; array of object, optional) — Credits applied to the line item before tax.
      - `amount` (`aig-billing-get-invoice-preview.response.200.result.invoice_lines.pretax_credit_amounts.amount`; number, required) — Credit applied, in US cents.
        - example: `500`
      - `type` (`aig-billing-get-invoice-preview.response.200.result.invoice_lines.pretax_credit_amounts.type`; string, required) — Credit type: `credit_balance_transaction` or `discount`.
        - example: `"credit_balance_transaction"`
      - `credit_balance_transaction` (`aig-billing-get-invoice-preview.response.200.result.invoice_lines.pretax_credit_amounts.credit_balance_transaction`; string, optional, nullable) — Credit balance transaction identifier, when `type` is `credit_balance_transaction`.
      - `discount` (`aig-billing-get-invoice-preview.response.200.result.invoice_lines.pretax_credit_amounts.discount`; string, optional, nullable) — Discount identifier, when `type` is `discount`.
  - `period_end` (`aig-billing-get-invoice-preview.response.200.result.period_end`; number, required) — End of the billing period, as a Unix timestamp in seconds.
    - example: `1702592000`
  - `period_start` (`aig-billing-get-invoice-preview.response.200.result.period_start`; number, required) — Start of the billing period, as a Unix timestamp in seconds.
    - example: `1700000000`
  - `status` (`aig-billing-get-invoice-preview.response.200.result.status`; string, required) — Invoice status.
    - one of `"draft"`, `"open"`, `"paid"`, `"uncollectible"`, `"void"` · example: `"draft"`
- `success` (`aig-billing-get-invoice-preview.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`aig-billing-get-invoice-preview.response.200.result_info`; object, optional)
  - `has_more` (`aig-billing-get-invoice-preview.response.200.result_info.has_more`; boolean, required)
  - `page` (`aig-billing-get-invoice-preview.response.200.result_info.page`; number, required)
  - `per_page` (`aig-billing-get-invoice-preview.response.200.result_info.per_page`; number, required)
  - `total_count` (`aig-billing-get-invoice-preview.response.200.result_info.total_count`; number, required)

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

- `errors` (`aig-billing-get-invoice-preview.response.400.errors`; array of object, required)
  - `code` (`aig-billing-get-invoice-preview.response.400.errors.code`; number, required)
  - `message` (`aig-billing-get-invoice-preview.response.400.errors.message`; string, required)
  - `action` (`aig-billing-get-invoice-preview.response.400.errors.action`; string, optional)
    - one of `"contact_support"`, `"contact_bank"`, `"change_payment_method"`, `"update_payment_details"`, `"authenticate"`, `"retry_authentication"`, `"restart_card_setup"`, `"wait"`, `"retry_later"`
  - `reason` (`aig-billing-get-invoice-preview.response.400.errors.reason`; string, optional)
    - one of `"no_default_card"`, `"payment_declined"`, `"issuer_declined"`, `"insufficient_funds"`, `"expired_card"`, `"incorrect_cvc"`, `"incorrect_postal_code"`, `"incorrect_address"`, `"incorrect_card_number"`, `"invalid_expiry"`, `"card_limit_exceeded"`, `"card_not_supported"`, `"currency_not_supported"`, `"prepaid_card_not_supported"`, `"payment_method_not_supported"`, `"authentication_required"`, `"authentication_failed"`, `"card_not_3ds_capable"`, `"card_setup_canceled"`, `"card_setup_processing"`, `"card_setup_incomplete"`, `"card_setup_not_started"`, `"payment_temporarily_unavailable"`
- `result` (`aig-billing-get-invoice-preview.response.400.result`; object, required, nullable)
- `success` (`aig-billing-get-invoice-preview.response.400.success`; boolean, required)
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

- `errors` (`aig-billing-get-invoice-preview.response.403.errors`; array of object, required)
  - `code` (`aig-billing-get-invoice-preview.response.403.errors.code`; number, required)
  - `message` (`aig-billing-get-invoice-preview.response.403.errors.message`; string, required)
  - `action` (`aig-billing-get-invoice-preview.response.403.errors.action`; string, optional)
    - one of `"contact_support"`, `"contact_bank"`, `"change_payment_method"`, `"update_payment_details"`, `"authenticate"`, `"retry_authentication"`, `"restart_card_setup"`, `"wait"`, `"retry_later"`
  - `reason` (`aig-billing-get-invoice-preview.response.403.errors.reason`; string, optional)
    - one of `"no_default_card"`, `"payment_declined"`, `"issuer_declined"`, `"insufficient_funds"`, `"expired_card"`, `"incorrect_cvc"`, `"incorrect_postal_code"`, `"incorrect_address"`, `"incorrect_card_number"`, `"invalid_expiry"`, `"card_limit_exceeded"`, `"card_not_supported"`, `"currency_not_supported"`, `"prepaid_card_not_supported"`, `"payment_method_not_supported"`, `"authentication_required"`, `"authentication_failed"`, `"card_not_3ds_capable"`, `"card_setup_canceled"`, `"card_setup_processing"`, `"card_setup_incomplete"`, `"card_setup_not_started"`, `"payment_temporarily_unavailable"`
- `result` (`aig-billing-get-invoice-preview.response.403.result`; object, required, nullable)
- `success` (`aig-billing-get-invoice-preview.response.403.success`; boolean, required)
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

- `errors` (`aig-billing-get-invoice-preview.response.404.errors`; array of object, required)
  - `code` (`aig-billing-get-invoice-preview.response.404.errors.code`; number, required)
  - `message` (`aig-billing-get-invoice-preview.response.404.errors.message`; string, required)
  - `action` (`aig-billing-get-invoice-preview.response.404.errors.action`; string, optional)
    - one of `"contact_support"`, `"contact_bank"`, `"change_payment_method"`, `"update_payment_details"`, `"authenticate"`, `"retry_authentication"`, `"restart_card_setup"`, `"wait"`, `"retry_later"`
  - `reason` (`aig-billing-get-invoice-preview.response.404.errors.reason`; string, optional)
    - one of `"no_default_card"`, `"payment_declined"`, `"issuer_declined"`, `"insufficient_funds"`, `"expired_card"`, `"incorrect_cvc"`, `"incorrect_postal_code"`, `"incorrect_address"`, `"incorrect_card_number"`, `"invalid_expiry"`, `"card_limit_exceeded"`, `"card_not_supported"`, `"currency_not_supported"`, `"prepaid_card_not_supported"`, `"payment_method_not_supported"`, `"authentication_required"`, `"authentication_failed"`, `"card_not_3ds_capable"`, `"card_setup_canceled"`, `"card_setup_processing"`, `"card_setup_incomplete"`, `"card_setup_not_started"`, `"payment_temporarily_unavailable"`
- `result` (`aig-billing-get-invoice-preview.response.404.result`; object, required, nullable)
- `success` (`aig-billing-get-invoice-preview.response.404.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/billing/methods/invoice-preview/index.md
