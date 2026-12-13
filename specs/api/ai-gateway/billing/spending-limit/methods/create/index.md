---
title: "Set spending limit (deprecated)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Set spending limit (deprecated)

> **Deprecated.**

Path: API Reference › AI Gateway › Billing › Spending Limit

`POST /accounts/{account_id}/ai-gateway/billing/spending-limit`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/billing/spending-limit`

Deprecated: spending limits can no longer be created, enabled, or modified and this endpoint always responds 403. Use the new AI Gateway spend limits instead: https://developers.cloudflare.com/ai-gateway/features/spend-limits/. Existing limits can be removed via DELETE /spending-limit.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `AI Gateway Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-billing-set-spending-limit.path.account_id`; string, required) — Cloudflare account ID.

## Request body

_Required._

- `amount` (`aig-billing-set-spending-limit.amount`; integer, required) — Spending limit amount in cents (min 100).
  - minimum: `100` · example: `10000`
- `duration` (`aig-billing-set-spending-limit.duration`; string, required) — Spending limit duration.
  - one of `"daily"`, `"weekly"`, `"monthly"` · example: `"monthly"`
- `strategy` (`aig-billing-set-spending-limit.strategy`; string, required) — Spending limit strategy.
  - one of `"fixed"`, `"sliding"` · example: `"fixed"`

## Example request

```json
{
  "amount": 10000,
  "duration": "monthly",
  "strategy": "fixed"
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/billing/spending-limit \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"amount":10000,"duration":"monthly","strategy":"fixed"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const spendingLimit = await client.aiGateway.billing.spendingLimit.create({
  account_id: 'account_id',
  amount: 10000,
  duration: 'monthly',
  strategy: 'fixed',
});

console.log(spendingLimit);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
spending_limit = client.ai_gateway.billing.spending_limit.create(
    account_id="account_id",
    amount=10000,
    duration="monthly",
    strategy="fixed",
)
print(spending_limit)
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
  spendingLimit, err := client.AIGateway.Billing.SpendingLimit.New(context.TODO(), ai_gateway.BillingSpendingLimitNewParams{
    AccountID: cloudflare.F("account_id"),
    Amount: cloudflare.F(int64(10000)),
    Duration: cloudflare.F(ai_gateway.BillingSpendingLimitNewParamsDurationMonthly),
    Strategy: cloudflare.F(ai_gateway.BillingSpendingLimitNewParamsStrategyFixed),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", spendingLimit)
}

```

## Responses

### 201

Spending limit created.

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
  "result": {},
  "result_info": {
    "has_more": true,
    "page": 0,
    "per_page": 0,
    "total_count": 0
  },
  "success": true
}
```

- `errors` (`aig-billing-set-spending-limit.response.201.errors`; array of object, required)
  - `code` (`aig-billing-set-spending-limit.response.201.errors.code`; number, required)
  - `message` (`aig-billing-set-spending-limit.response.201.errors.message`; string, required)
- `messages` (`aig-billing-set-spending-limit.response.201.messages`; array of object, required)
  - `code` (`aig-billing-set-spending-limit.response.201.messages.code`; number, required)
  - `message` (`aig-billing-set-spending-limit.response.201.messages.message`; string, required)
- `result` (`aig-billing-set-spending-limit.response.201.result`; object, required)
- `success` (`aig-billing-set-spending-limit.response.201.success`; boolean, required)
  - one of `true`
- `result_info` (`aig-billing-set-spending-limit.response.201.result_info`; object, optional)
  - `has_more` (`aig-billing-set-spending-limit.response.201.result_info.has_more`; boolean, required)
  - `page` (`aig-billing-set-spending-limit.response.201.result_info.page`; number, required)
  - `per_page` (`aig-billing-set-spending-limit.response.201.result_info.per_page`; number, required)
  - `total_count` (`aig-billing-set-spending-limit.response.201.result_info.total_count`; number, required)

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

- `errors` (`aig-billing-set-spending-limit.response.400.errors`; array of object, required)
  - `code` (`aig-billing-set-spending-limit.response.400.errors.code`; number, required)
  - `message` (`aig-billing-set-spending-limit.response.400.errors.message`; string, required)
  - `action` (`aig-billing-set-spending-limit.response.400.errors.action`; string, optional)
    - one of `"contact_support"`, `"contact_bank"`, `"change_payment_method"`, `"update_payment_details"`, `"authenticate"`, `"retry_authentication"`, `"restart_card_setup"`, `"wait"`, `"retry_later"`
  - `reason` (`aig-billing-set-spending-limit.response.400.errors.reason`; string, optional)
    - one of `"no_default_card"`, `"payment_declined"`, `"issuer_declined"`, `"insufficient_funds"`, `"expired_card"`, `"incorrect_cvc"`, `"incorrect_postal_code"`, `"incorrect_address"`, `"incorrect_card_number"`, `"invalid_expiry"`, `"card_limit_exceeded"`, `"card_not_supported"`, `"currency_not_supported"`, `"prepaid_card_not_supported"`, `"payment_method_not_supported"`, `"authentication_required"`, `"authentication_failed"`, `"card_not_3ds_capable"`, `"card_setup_canceled"`, `"card_setup_processing"`, `"card_setup_incomplete"`, `"card_setup_not_started"`, `"payment_temporarily_unavailable"`
- `result` (`aig-billing-set-spending-limit.response.400.result`; object, required, nullable)
- `success` (`aig-billing-set-spending-limit.response.400.success`; boolean, required)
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

- `errors` (`aig-billing-set-spending-limit.response.403.errors`; array of object, required)
  - `code` (`aig-billing-set-spending-limit.response.403.errors.code`; number, required)
  - `message` (`aig-billing-set-spending-limit.response.403.errors.message`; string, required)
  - `action` (`aig-billing-set-spending-limit.response.403.errors.action`; string, optional)
    - one of `"contact_support"`, `"contact_bank"`, `"change_payment_method"`, `"update_payment_details"`, `"authenticate"`, `"retry_authentication"`, `"restart_card_setup"`, `"wait"`, `"retry_later"`
  - `reason` (`aig-billing-set-spending-limit.response.403.errors.reason`; string, optional)
    - one of `"no_default_card"`, `"payment_declined"`, `"issuer_declined"`, `"insufficient_funds"`, `"expired_card"`, `"incorrect_cvc"`, `"incorrect_postal_code"`, `"incorrect_address"`, `"incorrect_card_number"`, `"invalid_expiry"`, `"card_limit_exceeded"`, `"card_not_supported"`, `"currency_not_supported"`, `"prepaid_card_not_supported"`, `"payment_method_not_supported"`, `"authentication_required"`, `"authentication_failed"`, `"card_not_3ds_capable"`, `"card_setup_canceled"`, `"card_setup_processing"`, `"card_setup_incomplete"`, `"card_setup_not_started"`, `"payment_temporarily_unavailable"`
- `result` (`aig-billing-set-spending-limit.response.403.result`; object, required, nullable)
- `success` (`aig-billing-set-spending-limit.response.403.success`; boolean, required)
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

- `errors` (`aig-billing-set-spending-limit.response.404.errors`; array of object, required)
  - `code` (`aig-billing-set-spending-limit.response.404.errors.code`; number, required)
  - `message` (`aig-billing-set-spending-limit.response.404.errors.message`; string, required)
  - `action` (`aig-billing-set-spending-limit.response.404.errors.action`; string, optional)
    - one of `"contact_support"`, `"contact_bank"`, `"change_payment_method"`, `"update_payment_details"`, `"authenticate"`, `"retry_authentication"`, `"restart_card_setup"`, `"wait"`, `"retry_later"`
  - `reason` (`aig-billing-set-spending-limit.response.404.errors.reason`; string, optional)
    - one of `"no_default_card"`, `"payment_declined"`, `"issuer_declined"`, `"insufficient_funds"`, `"expired_card"`, `"incorrect_cvc"`, `"incorrect_postal_code"`, `"incorrect_address"`, `"incorrect_card_number"`, `"invalid_expiry"`, `"card_limit_exceeded"`, `"card_not_supported"`, `"currency_not_supported"`, `"prepaid_card_not_supported"`, `"payment_method_not_supported"`, `"authentication_required"`, `"authentication_failed"`, `"card_not_3ds_capable"`, `"card_setup_canceled"`, `"card_setup_processing"`, `"card_setup_incomplete"`, `"card_setup_not_started"`, `"payment_temporarily_unavailable"`
- `result` (`aig-billing-set-spending-limit.response.404.result`; object, required, nullable)
- `success` (`aig-billing-set-spending-limit.response.404.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/billing/spending-limit/methods/create/index.md
