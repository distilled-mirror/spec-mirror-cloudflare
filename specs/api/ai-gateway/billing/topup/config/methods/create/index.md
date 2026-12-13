---
title: "Set auto top-up configuration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Set auto top-up configuration

Path: API Reference › AI Gateway › Billing › Topup › Config

`POST /accounts/{account_id}/ai-gateway/billing/topup/config`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/billing/topup/config`

Configure auto top-up with a balance threshold and top-up amount. Requests that add a payment method first return authentication details. The configuration is saved only after the authenticated setup is submitted. Dashboard sessions only: API token, OAuth, and service credentials are rejected with 403.

Accepted token permissions (at least one required): `Billing Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-billing-set-topup-config.path.account_id`; string, required) — Cloudflare account ID.

## Request body

_Required._

Every option has:

- `amount` (`<option>.amount`; integer, required) — Auto top-up amount in cents (min 1000).
  - minimum: `1000` · example: `5000`
- `threshold` (`<option>.threshold`; integer, required) — Balance threshold in cents that triggers auto top-up (min 500).
  - minimum: `500` · example: `500`

Any of the following, each adding:

- `object` (`aig-billing-set-topup-config.1`)
- `object` (`aig-billing-set-topup-config.2`)
  - `consent_version` (`aig-billing-set-topup-config.2.consent_version`; string, required) — Version of the off-session auto-top-up consent accepted by the user.
    - maxLength: `100` · minLength: `1` · example: `"auto-topup-v1"`
  - `payment_method_id` (`aig-billing-set-topup-config.2.payment_method_id`; string, required) — Card to authenticate for future automatic top-ups.
    - example: `"pm_123"`
  - `setup_idempotency_key` (`aig-billing-set-topup-config.2.setup_idempotency_key`; string, required) — Client-generated UUID that makes payment-method setup safe to retry.
    - format: `uuid` · example: `"f6af84c0-12d6-4c46-840d-2e4934df85e1"`
  - `contract_version` (`aig-billing-set-topup-config.2.contract_version`; number, optional) — Set to 2 to pin auto top-up to this card instead of the default. Read when card setup starts; completion follows the setup.
    - one of `2` · example: `2`
  - `setup_intent_id` (`aig-billing-set-topup-config.2.setup_intent_id`; string, optional) — Successfully confirmed payment-method setup identifier.
    - example: `"seti_123"`

## Example request

```json
{
  "amount": 5000,
  "threshold": 500
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/billing/topup/config \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"amount":5000,"threshold":500}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const config = await client.aiGateway.billing.topup.config.create({
  account_id: 'account_id',
  amount: 5000,
  threshold: 500,
});

console.log(config);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
config = client.ai_gateway.billing.topup.config.create(
    account_id="account_id",
    amount=5000,
    threshold=500,
)
print(config)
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
  config, err := client.AIGateway.Billing.Topup.Config.New(context.TODO(), ai_gateway.BillingTopupConfigNewParams{
    AccountID: cloudflare.F("account_id"),
    Body: ai_gateway.BillingTopupConfigNewParamsBodyObject{
      Amount: cloudflare.F(int64(5000)),
      Threshold: cloudflare.F(int64(500)),
    },
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", config)
}

```

## Responses

### 200

Auto top-up configuration saved, or card authentication required.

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
    "amount": 5000,
    "threshold": 500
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

- `errors` (`aig-billing-set-topup-config.response.200.errors`; array of object, required)
  - `code` (`aig-billing-set-topup-config.response.200.errors.code`; number, required)
  - `message` (`aig-billing-set-topup-config.response.200.errors.message`; string, required)
- `messages` (`aig-billing-set-topup-config.response.200.messages`; array of object, required)
  - `code` (`aig-billing-set-topup-config.response.200.messages.code`; number, required)
  - `message` (`aig-billing-set-topup-config.response.200.messages.message`; string, required)
- `result` (`aig-billing-set-topup-config.response.200.result`; aig-billing\_SetTopupConfigResult, required)
  - every option has:
    - `amount` (`<option>.amount`; number, required) — Auto top-up amount in cents from the request.
      - example: `5000`
    - `threshold` (`<option>.threshold`; number, required) — Balance threshold in cents from the request.
      - example: `500`
  - any of the following, each adding:
    - `object` (`aig-billing-set-topup-config.response.200.result.1`)
    - `object` (`aig-billing-set-topup-config.response.200.result.2`)
      - `status` (`aig-billing-set-topup-config.response.200.result.2.status`; string, required) — Auto top-up is saved.
        - one of `"configured"`
    - `object` (`aig-billing-set-topup-config.response.200.result.3`)
      - `client_secret` (`aig-billing-set-topup-config.response.200.result.3.client_secret`; string, required) — Client secret used to complete card authentication.
      - `setup_intent_id` (`aig-billing-set-topup-config.response.200.result.3.setup_intent_id`; string, required) — Card setup identifier to send back as `setup_intent_id` once authenticated.
        - example: `"seti_123"`
      - `status` (`aig-billing-set-topup-config.response.200.result.3.status`; string, required) — The card must be authenticated with `client_secret` before auto top-up is saved. Then send the request again with `setup_intent_id`.
        - one of `"requires_action"`
- `success` (`aig-billing-set-topup-config.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`aig-billing-set-topup-config.response.200.result_info`; object, optional)
  - `has_more` (`aig-billing-set-topup-config.response.200.result_info.has_more`; boolean, required)
  - `page` (`aig-billing-set-topup-config.response.200.result_info.page`; number, required)
  - `per_page` (`aig-billing-set-topup-config.response.200.result_info.per_page`; number, required)
  - `total_count` (`aig-billing-set-topup-config.response.200.result_info.total_count`; number, required)

### 400

Bad request, or the payment method can't be used for auto top-up. A refused payment method carries the error's `reason` and `action`.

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

- `errors` (`aig-billing-set-topup-config.response.400.errors`; array of object, required)
  - `code` (`aig-billing-set-topup-config.response.400.errors.code`; number, required)
  - `message` (`aig-billing-set-topup-config.response.400.errors.message`; string, required)
  - `action` (`aig-billing-set-topup-config.response.400.errors.action`; string, optional)
    - one of `"contact_support"`, `"contact_bank"`, `"change_payment_method"`, `"update_payment_details"`, `"authenticate"`, `"retry_authentication"`, `"restart_card_setup"`, `"wait"`, `"retry_later"`
  - `reason` (`aig-billing-set-topup-config.response.400.errors.reason`; string, optional)
    - one of `"no_default_card"`, `"payment_declined"`, `"issuer_declined"`, `"insufficient_funds"`, `"expired_card"`, `"incorrect_cvc"`, `"incorrect_postal_code"`, `"incorrect_address"`, `"incorrect_card_number"`, `"invalid_expiry"`, `"card_limit_exceeded"`, `"card_not_supported"`, `"currency_not_supported"`, `"prepaid_card_not_supported"`, `"payment_method_not_supported"`, `"authentication_required"`, `"authentication_failed"`, `"card_not_3ds_capable"`, `"card_setup_canceled"`, `"card_setup_processing"`, `"card_setup_incomplete"`, `"card_setup_not_started"`, `"payment_temporarily_unavailable"`
- `result` (`aig-billing-set-topup-config.response.400.result`; object, required, nullable)
- `success` (`aig-billing-set-topup-config.response.400.success`; boolean, required)
  - one of `false`

### 402

Payment required — the payment method was declined during activation.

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

- `errors` (`aig-billing-set-topup-config.response.402.errors`; array of object, required)
  - `code` (`aig-billing-set-topup-config.response.402.errors.code`; number, required)
  - `message` (`aig-billing-set-topup-config.response.402.errors.message`; string, required)
  - `action` (`aig-billing-set-topup-config.response.402.errors.action`; string, optional)
    - one of `"contact_support"`, `"contact_bank"`, `"change_payment_method"`, `"update_payment_details"`, `"authenticate"`, `"retry_authentication"`, `"restart_card_setup"`, `"wait"`, `"retry_later"`
  - `reason` (`aig-billing-set-topup-config.response.402.errors.reason`; string, optional)
    - one of `"no_default_card"`, `"payment_declined"`, `"issuer_declined"`, `"insufficient_funds"`, `"expired_card"`, `"incorrect_cvc"`, `"incorrect_postal_code"`, `"incorrect_address"`, `"incorrect_card_number"`, `"invalid_expiry"`, `"card_limit_exceeded"`, `"card_not_supported"`, `"currency_not_supported"`, `"prepaid_card_not_supported"`, `"payment_method_not_supported"`, `"authentication_required"`, `"authentication_failed"`, `"card_not_3ds_capable"`, `"card_setup_canceled"`, `"card_setup_processing"`, `"card_setup_incomplete"`, `"card_setup_not_started"`, `"payment_temporarily_unavailable"`
- `result` (`aig-billing-set-topup-config.response.402.result`; object, required, nullable)
- `success` (`aig-billing-set-topup-config.response.402.success`; boolean, required)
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

- `errors` (`aig-billing-set-topup-config.response.403.errors`; array of object, required)
  - `code` (`aig-billing-set-topup-config.response.403.errors.code`; number, required)
  - `message` (`aig-billing-set-topup-config.response.403.errors.message`; string, required)
  - `action` (`aig-billing-set-topup-config.response.403.errors.action`; string, optional)
    - one of `"contact_support"`, `"contact_bank"`, `"change_payment_method"`, `"update_payment_details"`, `"authenticate"`, `"retry_authentication"`, `"restart_card_setup"`, `"wait"`, `"retry_later"`
  - `reason` (`aig-billing-set-topup-config.response.403.errors.reason`; string, optional)
    - one of `"no_default_card"`, `"payment_declined"`, `"issuer_declined"`, `"insufficient_funds"`, `"expired_card"`, `"incorrect_cvc"`, `"incorrect_postal_code"`, `"incorrect_address"`, `"incorrect_card_number"`, `"invalid_expiry"`, `"card_limit_exceeded"`, `"card_not_supported"`, `"currency_not_supported"`, `"prepaid_card_not_supported"`, `"payment_method_not_supported"`, `"authentication_required"`, `"authentication_failed"`, `"card_not_3ds_capable"`, `"card_setup_canceled"`, `"card_setup_processing"`, `"card_setup_incomplete"`, `"card_setup_not_started"`, `"payment_temporarily_unavailable"`
- `result` (`aig-billing-set-topup-config.response.403.result`; object, required, nullable)
- `success` (`aig-billing-set-topup-config.response.403.success`; boolean, required)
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

- `errors` (`aig-billing-set-topup-config.response.404.errors`; array of object, required)
  - `code` (`aig-billing-set-topup-config.response.404.errors.code`; number, required)
  - `message` (`aig-billing-set-topup-config.response.404.errors.message`; string, required)
  - `action` (`aig-billing-set-topup-config.response.404.errors.action`; string, optional)
    - one of `"contact_support"`, `"contact_bank"`, `"change_payment_method"`, `"update_payment_details"`, `"authenticate"`, `"retry_authentication"`, `"restart_card_setup"`, `"wait"`, `"retry_later"`
  - `reason` (`aig-billing-set-topup-config.response.404.errors.reason`; string, optional)
    - one of `"no_default_card"`, `"payment_declined"`, `"issuer_declined"`, `"insufficient_funds"`, `"expired_card"`, `"incorrect_cvc"`, `"incorrect_postal_code"`, `"incorrect_address"`, `"incorrect_card_number"`, `"invalid_expiry"`, `"card_limit_exceeded"`, `"card_not_supported"`, `"currency_not_supported"`, `"prepaid_card_not_supported"`, `"payment_method_not_supported"`, `"authentication_required"`, `"authentication_failed"`, `"card_not_3ds_capable"`, `"card_setup_canceled"`, `"card_setup_processing"`, `"card_setup_incomplete"`, `"card_setup_not_started"`, `"payment_temporarily_unavailable"`
- `result` (`aig-billing-set-topup-config.response.404.result`; object, required, nullable)
- `success` (`aig-billing-set-topup-config.response.404.success`; boolean, required)
  - one of `false`

### 409

Card setup is incomplete or already used, the default payment method changed, or synchronous activation disabled auto top-up.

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

- `errors` (`aig-billing-set-topup-config.response.409.errors`; array of object, required)
  - `code` (`aig-billing-set-topup-config.response.409.errors.code`; number, required)
  - `message` (`aig-billing-set-topup-config.response.409.errors.message`; string, required)
  - `action` (`aig-billing-set-topup-config.response.409.errors.action`; string, optional)
    - one of `"contact_support"`, `"contact_bank"`, `"change_payment_method"`, `"update_payment_details"`, `"authenticate"`, `"retry_authentication"`, `"restart_card_setup"`, `"wait"`, `"retry_later"`
  - `reason` (`aig-billing-set-topup-config.response.409.errors.reason`; string, optional)
    - one of `"no_default_card"`, `"payment_declined"`, `"issuer_declined"`, `"insufficient_funds"`, `"expired_card"`, `"incorrect_cvc"`, `"incorrect_postal_code"`, `"incorrect_address"`, `"incorrect_card_number"`, `"invalid_expiry"`, `"card_limit_exceeded"`, `"card_not_supported"`, `"currency_not_supported"`, `"prepaid_card_not_supported"`, `"payment_method_not_supported"`, `"authentication_required"`, `"authentication_failed"`, `"card_not_3ds_capable"`, `"card_setup_canceled"`, `"card_setup_processing"`, `"card_setup_incomplete"`, `"card_setup_not_started"`, `"payment_temporarily_unavailable"`
- `result` (`aig-billing-set-topup-config.response.409.result`; object, required, nullable)
- `success` (`aig-billing-set-topup-config.response.409.success`; boolean, required)
  - one of `false`

### 503

Auto top-up setup is temporarily unavailable. Please try again later.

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

- `errors` (`aig-billing-set-topup-config.response.503.errors`; array of object, required)
  - `code` (`aig-billing-set-topup-config.response.503.errors.code`; number, required)
  - `message` (`aig-billing-set-topup-config.response.503.errors.message`; string, required)
  - `action` (`aig-billing-set-topup-config.response.503.errors.action`; string, optional)
    - one of `"contact_support"`, `"contact_bank"`, `"change_payment_method"`, `"update_payment_details"`, `"authenticate"`, `"retry_authentication"`, `"restart_card_setup"`, `"wait"`, `"retry_later"`
  - `reason` (`aig-billing-set-topup-config.response.503.errors.reason`; string, optional)
    - one of `"no_default_card"`, `"payment_declined"`, `"issuer_declined"`, `"insufficient_funds"`, `"expired_card"`, `"incorrect_cvc"`, `"incorrect_postal_code"`, `"incorrect_address"`, `"incorrect_card_number"`, `"invalid_expiry"`, `"card_limit_exceeded"`, `"card_not_supported"`, `"currency_not_supported"`, `"prepaid_card_not_supported"`, `"payment_method_not_supported"`, `"authentication_required"`, `"authentication_failed"`, `"card_not_3ds_capable"`, `"card_setup_canceled"`, `"card_setup_processing"`, `"card_setup_incomplete"`, `"card_setup_not_started"`, `"payment_temporarily_unavailable"`
- `result` (`aig-billing-set-topup-config.response.503.result`; object, required, nullable)
- `success` (`aig-billing-set-topup-config.response.503.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/billing/topup/config/methods/create/index.md
