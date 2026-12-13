---
title: "Create a top-up"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a top-up

Path: API Reference › AI Gateway › Billing › Topup

`POST /accounts/{account_id}/ai-gateway/billing/topup`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/billing/topup`

Create a credit top-up for the given account, charged to the account's default payment method. Requires a dashboard session; API token, OAuth, and service credentials receive 403.

Accepted token permissions (at least one required): `Billing Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-billing-create-topup.path.account_id`; string, required) — Cloudflare account ID.

## Request body

_Required._

- `amount` (`aig-billing-create-topup.amount`; integer, required) — Top-up amount in cents (min 1000).
  - minimum: `1000` · example: `5000`
- `payment_method_id` (`aig-billing-create-topup.payment_method_id`; string, optional) — Payment method to charge instead of the customer's default payment method.
  - example: `"pm_123"`

## Example request

```json
{
  "amount": 5000,
  "payment_method_id": "pm_123"
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/billing/topup \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"amount":5000}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const topup = await client.aiGateway.billing.topup.create({
  account_id: 'account_id',
  amount: 5000,
});

console.log(topup.payment_intent_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
topup = client.ai_gateway.billing.topup.create(
    account_id="account_id",
    amount=5000,
)
print(topup.payment_intent_id)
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
  topup, err := client.AIGateway.Billing.Topup.New(context.TODO(), ai_gateway.BillingTopupNewParams{
    AccountID: cloudflare.F("account_id"),
    Amount: cloudflare.F(int64(5000)),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", topup.PaymentIntentID)
}

```

## Responses

### 200

Top-up initiated successfully.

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
    "brand": "string",
    "client_secret": "string",
    "last4": "string",
    "onboarding": true,
    "payment_intent_id": "string"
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

- `errors` (`aig-billing-create-topup.response.200.errors`; array of object, required)
  - `code` (`aig-billing-create-topup.response.200.errors.code`; number, required)
  - `message` (`aig-billing-create-topup.response.200.errors.message`; string, required)
- `messages` (`aig-billing-create-topup.response.200.messages`; array of object, required)
  - `code` (`aig-billing-create-topup.response.200.messages.code`; number, required)
  - `message` (`aig-billing-create-topup.response.200.messages.message`; string, required)
- `result` (`aig-billing-create-topup.response.200.result`; object, required)
  - `client_secret` (`aig-billing-create-topup.response.200.result.client_secret`; string, required, nullable) — Client secret used to complete payment authentication.
  - `onboarding` (`aig-billing-create-topup.response.200.result.onboarding`; boolean, required) — Whether the user was already onboarded.
  - `payment_intent_id` (`aig-billing-create-topup.response.200.result.payment_intent_id`; string, required) — Top-up payment identifier.
  - `brand` (`aig-billing-create-topup.response.200.result.brand`; string, optional) — Card brand (visa, mastercard, etc.).
  - `last4` (`aig-billing-create-topup.response.200.result.last4`; string, optional) — Last 4 digits of card.
- `success` (`aig-billing-create-topup.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`aig-billing-create-topup.response.200.result_info`; object, optional)
  - `has_more` (`aig-billing-create-topup.response.200.result_info.has_more`; boolean, required)
  - `page` (`aig-billing-create-topup.response.200.result_info.page`; number, required)
  - `per_page` (`aig-billing-create-topup.response.200.result_info.per_page`; number, required)
  - `total_count` (`aig-billing-create-topup.response.200.result_info.total_count`; number, required)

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

- `errors` (`aig-billing-create-topup.response.400.errors`; array of object, required)
  - `code` (`aig-billing-create-topup.response.400.errors.code`; number, required)
  - `message` (`aig-billing-create-topup.response.400.errors.message`; string, required)
  - `action` (`aig-billing-create-topup.response.400.errors.action`; string, optional)
    - one of `"contact_support"`, `"contact_bank"`, `"change_payment_method"`, `"update_payment_details"`, `"authenticate"`, `"retry_authentication"`, `"restart_card_setup"`, `"wait"`, `"retry_later"`
  - `reason` (`aig-billing-create-topup.response.400.errors.reason`; string, optional)
    - one of `"no_default_card"`, `"payment_declined"`, `"issuer_declined"`, `"insufficient_funds"`, `"expired_card"`, `"incorrect_cvc"`, `"incorrect_postal_code"`, `"incorrect_address"`, `"incorrect_card_number"`, `"invalid_expiry"`, `"card_limit_exceeded"`, `"card_not_supported"`, `"currency_not_supported"`, `"prepaid_card_not_supported"`, `"payment_method_not_supported"`, `"authentication_required"`, `"authentication_failed"`, `"card_not_3ds_capable"`, `"card_setup_canceled"`, `"card_setup_processing"`, `"card_setup_incomplete"`, `"card_setup_not_started"`, `"payment_temporarily_unavailable"`
- `result` (`aig-billing-create-topup.response.400.result`; object, required, nullable)
- `success` (`aig-billing-create-topup.response.400.success`; boolean, required)
  - one of `false`

### 402

Payment required — the payment method was declined, or it can't be used for top-ups and no payment was attempted. The error's `reason` and `action` tell the two apart.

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

- `errors` (`aig-billing-create-topup.response.402.errors`; array of object, required)
  - `code` (`aig-billing-create-topup.response.402.errors.code`; number, required)
  - `message` (`aig-billing-create-topup.response.402.errors.message`; string, required)
  - `action` (`aig-billing-create-topup.response.402.errors.action`; string, optional)
    - one of `"contact_support"`, `"contact_bank"`, `"change_payment_method"`, `"update_payment_details"`, `"authenticate"`, `"retry_authentication"`, `"restart_card_setup"`, `"wait"`, `"retry_later"`
  - `reason` (`aig-billing-create-topup.response.402.errors.reason`; string, optional)
    - one of `"no_default_card"`, `"payment_declined"`, `"issuer_declined"`, `"insufficient_funds"`, `"expired_card"`, `"incorrect_cvc"`, `"incorrect_postal_code"`, `"incorrect_address"`, `"incorrect_card_number"`, `"invalid_expiry"`, `"card_limit_exceeded"`, `"card_not_supported"`, `"currency_not_supported"`, `"prepaid_card_not_supported"`, `"payment_method_not_supported"`, `"authentication_required"`, `"authentication_failed"`, `"card_not_3ds_capable"`, `"card_setup_canceled"`, `"card_setup_processing"`, `"card_setup_incomplete"`, `"card_setup_not_started"`, `"payment_temporarily_unavailable"`
- `result` (`aig-billing-create-topup.response.402.result`; object, required, nullable)
- `success` (`aig-billing-create-topup.response.402.success`; boolean, required)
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

- `errors` (`aig-billing-create-topup.response.403.errors`; array of object, required)
  - `code` (`aig-billing-create-topup.response.403.errors.code`; number, required)
  - `message` (`aig-billing-create-topup.response.403.errors.message`; string, required)
  - `action` (`aig-billing-create-topup.response.403.errors.action`; string, optional)
    - one of `"contact_support"`, `"contact_bank"`, `"change_payment_method"`, `"update_payment_details"`, `"authenticate"`, `"retry_authentication"`, `"restart_card_setup"`, `"wait"`, `"retry_later"`
  - `reason` (`aig-billing-create-topup.response.403.errors.reason`; string, optional)
    - one of `"no_default_card"`, `"payment_declined"`, `"issuer_declined"`, `"insufficient_funds"`, `"expired_card"`, `"incorrect_cvc"`, `"incorrect_postal_code"`, `"incorrect_address"`, `"incorrect_card_number"`, `"invalid_expiry"`, `"card_limit_exceeded"`, `"card_not_supported"`, `"currency_not_supported"`, `"prepaid_card_not_supported"`, `"payment_method_not_supported"`, `"authentication_required"`, `"authentication_failed"`, `"card_not_3ds_capable"`, `"card_setup_canceled"`, `"card_setup_processing"`, `"card_setup_incomplete"`, `"card_setup_not_started"`, `"payment_temporarily_unavailable"`
- `result` (`aig-billing-create-topup.response.403.result`; object, required, nullable)
- `success` (`aig-billing-create-topup.response.403.success`; boolean, required)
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

- `errors` (`aig-billing-create-topup.response.404.errors`; array of object, required)
  - `code` (`aig-billing-create-topup.response.404.errors.code`; number, required)
  - `message` (`aig-billing-create-topup.response.404.errors.message`; string, required)
  - `action` (`aig-billing-create-topup.response.404.errors.action`; string, optional)
    - one of `"contact_support"`, `"contact_bank"`, `"change_payment_method"`, `"update_payment_details"`, `"authenticate"`, `"retry_authentication"`, `"restart_card_setup"`, `"wait"`, `"retry_later"`
  - `reason` (`aig-billing-create-topup.response.404.errors.reason`; string, optional)
    - one of `"no_default_card"`, `"payment_declined"`, `"issuer_declined"`, `"insufficient_funds"`, `"expired_card"`, `"incorrect_cvc"`, `"incorrect_postal_code"`, `"incorrect_address"`, `"incorrect_card_number"`, `"invalid_expiry"`, `"card_limit_exceeded"`, `"card_not_supported"`, `"currency_not_supported"`, `"prepaid_card_not_supported"`, `"payment_method_not_supported"`, `"authentication_required"`, `"authentication_failed"`, `"card_not_3ds_capable"`, `"card_setup_canceled"`, `"card_setup_processing"`, `"card_setup_incomplete"`, `"card_setup_not_started"`, `"payment_temporarily_unavailable"`
- `result` (`aig-billing-create-topup.response.404.result`; object, required, nullable)
- `success` (`aig-billing-create-topup.response.404.success`; boolean, required)
  - one of `false`

### 503

Top-up is temporarily unavailable; no payment was initiated.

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

- `errors` (`aig-billing-create-topup.response.503.errors`; array of object, required)
  - `code` (`aig-billing-create-topup.response.503.errors.code`; number, required)
  - `message` (`aig-billing-create-topup.response.503.errors.message`; string, required)
  - `action` (`aig-billing-create-topup.response.503.errors.action`; string, optional)
    - one of `"contact_support"`, `"contact_bank"`, `"change_payment_method"`, `"update_payment_details"`, `"authenticate"`, `"retry_authentication"`, `"restart_card_setup"`, `"wait"`, `"retry_later"`
  - `reason` (`aig-billing-create-topup.response.503.errors.reason`; string, optional)
    - one of `"no_default_card"`, `"payment_declined"`, `"issuer_declined"`, `"insufficient_funds"`, `"expired_card"`, `"incorrect_cvc"`, `"incorrect_postal_code"`, `"incorrect_address"`, `"incorrect_card_number"`, `"invalid_expiry"`, `"card_limit_exceeded"`, `"card_not_supported"`, `"currency_not_supported"`, `"prepaid_card_not_supported"`, `"payment_method_not_supported"`, `"authentication_required"`, `"authentication_failed"`, `"card_not_3ds_capable"`, `"card_setup_canceled"`, `"card_setup_processing"`, `"card_setup_incomplete"`, `"card_setup_not_started"`, `"payment_temporarily_unavailable"`
- `result` (`aig-billing-create-topup.response.503.result`; object, required, nullable)
- `success` (`aig-billing-create-topup.response.503.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/billing/topup/methods/create/index.md
