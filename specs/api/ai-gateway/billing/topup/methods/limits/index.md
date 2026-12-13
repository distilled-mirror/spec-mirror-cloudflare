---
title: "Get account top-up limits (deprecated)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get account top-up limits (deprecated)

> **Deprecated.**

Path: API Reference › AI Gateway › Billing › Topup

`GET /accounts/{account_id}/ai-gateway/billing/topup/limits`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/billing/topup/limits`

Deprecated: use `manual_topup.limits` from GET /topup/eligibility. Retrieve the minimum and maximum allowed top-up amounts (in cents) for this account.

Accepted token permissions (at least one required): `AI Gateway Metadata Read`, `AI Search Index Engine`, `Auto Rag Write Run Engine`, `AI Gateway Write`, `AI Gateway Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-billing-get-topup-limits.path.account_id`; string, required) — Cloudflare account ID.

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/billing/topup/limits \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Top-up limits retrieved.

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
    "currency": "USD",
    "max_cents": 100000,
    "min_cents": 1000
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

- `errors` (`aig-billing-get-topup-limits.response.200.errors`; array of object, required)
  - `code` (`aig-billing-get-topup-limits.response.200.errors.code`; number, required)
  - `message` (`aig-billing-get-topup-limits.response.200.errors.message`; string, required)
- `messages` (`aig-billing-get-topup-limits.response.200.messages`; array of object, required)
  - `code` (`aig-billing-get-topup-limits.response.200.messages.code`; number, required)
  - `message` (`aig-billing-get-topup-limits.response.200.messages.message`; string, required)
- `result` (`aig-billing-get-topup-limits.response.200.result`; object, required)
  - `currency` (`aig-billing-get-topup-limits.response.200.result.currency`; string, required) — ISO 4217 currency code.
    - example: `"USD"`
  - `max_cents` (`aig-billing-get-topup-limits.response.200.result.max_cents`; integer, required) — Maximum allowed top-up amount in cents.
    - example: `100000`
  - `min_cents` (`aig-billing-get-topup-limits.response.200.result.min_cents`; integer, required) — Minimum allowed top-up amount in cents.
    - example: `1000`
- `success` (`aig-billing-get-topup-limits.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`aig-billing-get-topup-limits.response.200.result_info`; object, optional)
  - `has_more` (`aig-billing-get-topup-limits.response.200.result_info.has_more`; boolean, required)
  - `page` (`aig-billing-get-topup-limits.response.200.result_info.page`; number, required)
  - `per_page` (`aig-billing-get-topup-limits.response.200.result_info.per_page`; number, required)
  - `total_count` (`aig-billing-get-topup-limits.response.200.result_info.total_count`; number, required)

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

- `errors` (`aig-billing-get-topup-limits.response.400.errors`; array of object, required)
  - `code` (`aig-billing-get-topup-limits.response.400.errors.code`; number, required)
  - `message` (`aig-billing-get-topup-limits.response.400.errors.message`; string, required)
  - `action` (`aig-billing-get-topup-limits.response.400.errors.action`; string, optional)
    - one of `"contact_support"`, `"contact_bank"`, `"change_payment_method"`, `"update_payment_details"`, `"authenticate"`, `"retry_authentication"`, `"restart_card_setup"`, `"wait"`, `"retry_later"`
  - `reason` (`aig-billing-get-topup-limits.response.400.errors.reason`; string, optional)
    - one of `"no_default_card"`, `"payment_declined"`, `"issuer_declined"`, `"insufficient_funds"`, `"expired_card"`, `"incorrect_cvc"`, `"incorrect_postal_code"`, `"incorrect_address"`, `"incorrect_card_number"`, `"invalid_expiry"`, `"card_limit_exceeded"`, `"card_not_supported"`, `"currency_not_supported"`, `"prepaid_card_not_supported"`, `"payment_method_not_supported"`, `"authentication_required"`, `"authentication_failed"`, `"card_not_3ds_capable"`, `"card_setup_canceled"`, `"card_setup_processing"`, `"card_setup_incomplete"`, `"card_setup_not_started"`, `"payment_temporarily_unavailable"`
- `result` (`aig-billing-get-topup-limits.response.400.result`; object, required, nullable)
- `success` (`aig-billing-get-topup-limits.response.400.success`; boolean, required)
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

- `errors` (`aig-billing-get-topup-limits.response.403.errors`; array of object, required)
  - `code` (`aig-billing-get-topup-limits.response.403.errors.code`; number, required)
  - `message` (`aig-billing-get-topup-limits.response.403.errors.message`; string, required)
  - `action` (`aig-billing-get-topup-limits.response.403.errors.action`; string, optional)
    - one of `"contact_support"`, `"contact_bank"`, `"change_payment_method"`, `"update_payment_details"`, `"authenticate"`, `"retry_authentication"`, `"restart_card_setup"`, `"wait"`, `"retry_later"`
  - `reason` (`aig-billing-get-topup-limits.response.403.errors.reason`; string, optional)
    - one of `"no_default_card"`, `"payment_declined"`, `"issuer_declined"`, `"insufficient_funds"`, `"expired_card"`, `"incorrect_cvc"`, `"incorrect_postal_code"`, `"incorrect_address"`, `"incorrect_card_number"`, `"invalid_expiry"`, `"card_limit_exceeded"`, `"card_not_supported"`, `"currency_not_supported"`, `"prepaid_card_not_supported"`, `"payment_method_not_supported"`, `"authentication_required"`, `"authentication_failed"`, `"card_not_3ds_capable"`, `"card_setup_canceled"`, `"card_setup_processing"`, `"card_setup_incomplete"`, `"card_setup_not_started"`, `"payment_temporarily_unavailable"`
- `result` (`aig-billing-get-topup-limits.response.403.result`; object, required, nullable)
- `success` (`aig-billing-get-topup-limits.response.403.success`; boolean, required)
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

- `errors` (`aig-billing-get-topup-limits.response.404.errors`; array of object, required)
  - `code` (`aig-billing-get-topup-limits.response.404.errors.code`; number, required)
  - `message` (`aig-billing-get-topup-limits.response.404.errors.message`; string, required)
  - `action` (`aig-billing-get-topup-limits.response.404.errors.action`; string, optional)
    - one of `"contact_support"`, `"contact_bank"`, `"change_payment_method"`, `"update_payment_details"`, `"authenticate"`, `"retry_authentication"`, `"restart_card_setup"`, `"wait"`, `"retry_later"`
  - `reason` (`aig-billing-get-topup-limits.response.404.errors.reason`; string, optional)
    - one of `"no_default_card"`, `"payment_declined"`, `"issuer_declined"`, `"insufficient_funds"`, `"expired_card"`, `"incorrect_cvc"`, `"incorrect_postal_code"`, `"incorrect_address"`, `"incorrect_card_number"`, `"invalid_expiry"`, `"card_limit_exceeded"`, `"card_not_supported"`, `"currency_not_supported"`, `"prepaid_card_not_supported"`, `"payment_method_not_supported"`, `"authentication_required"`, `"authentication_failed"`, `"card_not_3ds_capable"`, `"card_setup_canceled"`, `"card_setup_processing"`, `"card_setup_incomplete"`, `"card_setup_not_started"`, `"payment_temporarily_unavailable"`
- `result` (`aig-billing-get-topup-limits.response.404.result`; object, required, nullable)
- `success` (`aig-billing-get-topup-limits.response.404.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/billing/topup/methods/limits/index.md
