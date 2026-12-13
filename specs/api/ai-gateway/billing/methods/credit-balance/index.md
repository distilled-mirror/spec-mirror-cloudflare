---
title: "Get credit balance"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get credit balance

Path: API Reference › AI Gateway › Billing

`GET /accounts/{account_id}/ai-gateway/billing/credit-balance`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/billing/credit-balance`

Retrieve the current credit balance, payment method info, and top-up configuration.

Accepted token permissions (at least one required): `AI Gateway Metadata Read`, `AI Search Index Engine`, `Auto Rag Write Run Engine`, `AI Gateway Write`, `AI Gateway Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-billing-get-credit-balance.path.account_id`; string, required) — Cloudflare account ID.

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/billing/credit-balance \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.aiGateway.billing.creditBalance({ account_id: 'account_id' });

console.log(response.balance);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.ai_gateway.billing.credit_balance(
    account_id="account_id",
)
print(response.balance)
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
  response, err := client.AIGateway.Billing.CreditBalance(context.TODO(), ai_gateway.BillingCreditBalanceParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Balance)
}

```

## Responses

### 200

Credit balance retrieved.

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
    "balance": 1250.5,
    "first_topup_success": true,
    "has_default_payment_method": true,
    "payment_method": {
      "brand": "visa",
      "last4": "4242"
    },
    "topup_config": {
      "amount": 5000,
      "disabledReason": "Payment failed after multiple retries",
      "error": "string",
      "lastFailedAt": 1700000000000,
      "threshold": 500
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

- `errors` (`aig-billing-get-credit-balance.response.200.errors`; array of object, required)
  - `code` (`aig-billing-get-credit-balance.response.200.errors.code`; number, required)
  - `message` (`aig-billing-get-credit-balance.response.200.errors.message`; string, required)
- `messages` (`aig-billing-get-credit-balance.response.200.messages`; array of object, required)
  - `code` (`aig-billing-get-credit-balance.response.200.messages.code`; number, required)
  - `message` (`aig-billing-get-credit-balance.response.200.messages.message`; string, required)
- `result` (`aig-billing-get-credit-balance.response.200.result`; object, required)
  - `balance` (`aig-billing-get-credit-balance.response.200.result.balance`; number, required) — Credit balance in US cents. Can be fractional, because usage is deducted in fractions of a cent, and is negative when usage overdraws it.
    - example: `1250.5`
  - `has_default_payment_method` (`aig-billing-get-credit-balance.response.200.result.has_default_payment_method`; boolean, required) — Whether AI Gateway billing has a default payment method for the account.
  - `payment_method` (`aig-billing-get-credit-balance.response.200.result.payment_method`; object, required, nullable) — The default payment method's card. Null when there is no default, it isn't a card, or it couldn't be read.
    - `brand` (`aig-billing-get-credit-balance.response.200.result.payment_method.brand`; string, optional) — Card brand, such as `visa`.
      - example: `"visa"`
    - `last4` (`aig-billing-get-credit-balance.response.200.result.payment_method.last4`; string, optional) — Last 4 digits of the card.
      - example: `"4242"`
  - `topup_config` (`aig-billing-get-credit-balance.response.200.result.topup_config`; object, required) — Auto top-up configuration, as GET /topup/config returns it.
    - `amount` (`aig-billing-get-credit-balance.response.200.result.topup_config.amount`; number, required, nullable) — Amount in cents that each auto top-up adds. 0 when auto top-up is off.
      - example: `5000`
    - `threshold` (`aig-billing-get-credit-balance.response.200.result.topup_config.threshold`; number, required, nullable) — Balance threshold in cents that triggers an auto top-up. 0 when auto top-up is off.
      - example: `500`
    - `disabledReason` (`aig-billing-get-credit-balance.response.200.result.topup_config.disabledReason`; string, optional, nullable) — Why auto top-up was stopped. Present only once it stopped.
      - example: `"Payment failed after multiple retries"`
    - `error` (`aig-billing-get-credit-balance.response.200.result.topup_config.error`; string, optional, nullable) — Message from the failure that stopped auto top-up. Present only once it stopped.
    - `lastFailedAt` (`aig-billing-get-credit-balance.response.200.result.topup_config.lastFailedAt`; number, optional, nullable) — When auto top-up was stopped, as a Unix timestamp in milliseconds. Present only once it stopped.
      - example: `1700000000000`
  - `first_topup_success` (`aig-billing-get-credit-balance.response.200.result.first_topup_success`; boolean, optional) — Whether the account completed its first top-up. Auto top-up can be set up only after it.
- `success` (`aig-billing-get-credit-balance.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`aig-billing-get-credit-balance.response.200.result_info`; object, optional)
  - `has_more` (`aig-billing-get-credit-balance.response.200.result_info.has_more`; boolean, required)
  - `page` (`aig-billing-get-credit-balance.response.200.result_info.page`; number, required)
  - `per_page` (`aig-billing-get-credit-balance.response.200.result_info.per_page`; number, required)
  - `total_count` (`aig-billing-get-credit-balance.response.200.result_info.total_count`; number, required)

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

- `errors` (`aig-billing-get-credit-balance.response.400.errors`; array of object, required)
  - `code` (`aig-billing-get-credit-balance.response.400.errors.code`; number, required)
  - `message` (`aig-billing-get-credit-balance.response.400.errors.message`; string, required)
  - `action` (`aig-billing-get-credit-balance.response.400.errors.action`; string, optional)
    - one of `"contact_support"`, `"contact_bank"`, `"change_payment_method"`, `"update_payment_details"`, `"authenticate"`, `"retry_authentication"`, `"restart_card_setup"`, `"wait"`, `"retry_later"`
  - `reason` (`aig-billing-get-credit-balance.response.400.errors.reason`; string, optional)
    - one of `"no_default_card"`, `"payment_declined"`, `"issuer_declined"`, `"insufficient_funds"`, `"expired_card"`, `"incorrect_cvc"`, `"incorrect_postal_code"`, `"incorrect_address"`, `"incorrect_card_number"`, `"invalid_expiry"`, `"card_limit_exceeded"`, `"card_not_supported"`, `"currency_not_supported"`, `"prepaid_card_not_supported"`, `"payment_method_not_supported"`, `"authentication_required"`, `"authentication_failed"`, `"card_not_3ds_capable"`, `"card_setup_canceled"`, `"card_setup_processing"`, `"card_setup_incomplete"`, `"card_setup_not_started"`, `"payment_temporarily_unavailable"`
- `result` (`aig-billing-get-credit-balance.response.400.result`; object, required, nullable)
- `success` (`aig-billing-get-credit-balance.response.400.success`; boolean, required)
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

- `errors` (`aig-billing-get-credit-balance.response.403.errors`; array of object, required)
  - `code` (`aig-billing-get-credit-balance.response.403.errors.code`; number, required)
  - `message` (`aig-billing-get-credit-balance.response.403.errors.message`; string, required)
  - `action` (`aig-billing-get-credit-balance.response.403.errors.action`; string, optional)
    - one of `"contact_support"`, `"contact_bank"`, `"change_payment_method"`, `"update_payment_details"`, `"authenticate"`, `"retry_authentication"`, `"restart_card_setup"`, `"wait"`, `"retry_later"`
  - `reason` (`aig-billing-get-credit-balance.response.403.errors.reason`; string, optional)
    - one of `"no_default_card"`, `"payment_declined"`, `"issuer_declined"`, `"insufficient_funds"`, `"expired_card"`, `"incorrect_cvc"`, `"incorrect_postal_code"`, `"incorrect_address"`, `"incorrect_card_number"`, `"invalid_expiry"`, `"card_limit_exceeded"`, `"card_not_supported"`, `"currency_not_supported"`, `"prepaid_card_not_supported"`, `"payment_method_not_supported"`, `"authentication_required"`, `"authentication_failed"`, `"card_not_3ds_capable"`, `"card_setup_canceled"`, `"card_setup_processing"`, `"card_setup_incomplete"`, `"card_setup_not_started"`, `"payment_temporarily_unavailable"`
- `result` (`aig-billing-get-credit-balance.response.403.result`; object, required, nullable)
- `success` (`aig-billing-get-credit-balance.response.403.success`; boolean, required)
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

- `errors` (`aig-billing-get-credit-balance.response.404.errors`; array of object, required)
  - `code` (`aig-billing-get-credit-balance.response.404.errors.code`; number, required)
  - `message` (`aig-billing-get-credit-balance.response.404.errors.message`; string, required)
  - `action` (`aig-billing-get-credit-balance.response.404.errors.action`; string, optional)
    - one of `"contact_support"`, `"contact_bank"`, `"change_payment_method"`, `"update_payment_details"`, `"authenticate"`, `"retry_authentication"`, `"restart_card_setup"`, `"wait"`, `"retry_later"`
  - `reason` (`aig-billing-get-credit-balance.response.404.errors.reason`; string, optional)
    - one of `"no_default_card"`, `"payment_declined"`, `"issuer_declined"`, `"insufficient_funds"`, `"expired_card"`, `"incorrect_cvc"`, `"incorrect_postal_code"`, `"incorrect_address"`, `"incorrect_card_number"`, `"invalid_expiry"`, `"card_limit_exceeded"`, `"card_not_supported"`, `"currency_not_supported"`, `"prepaid_card_not_supported"`, `"payment_method_not_supported"`, `"authentication_required"`, `"authentication_failed"`, `"card_not_3ds_capable"`, `"card_setup_canceled"`, `"card_setup_processing"`, `"card_setup_incomplete"`, `"card_setup_not_started"`, `"payment_temporarily_unavailable"`
- `result` (`aig-billing-get-credit-balance.response.404.result`; object, required, nullable)
- `success` (`aig-billing-get-credit-balance.response.404.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/billing/methods/credit-balance/index.md
