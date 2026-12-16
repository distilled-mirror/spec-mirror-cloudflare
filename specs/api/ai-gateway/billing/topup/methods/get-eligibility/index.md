---
title: "Get top-up eligibility"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get top-up eligibility

Path: API Reference › AI Gateway › Billing › Topup

`GET /accounts/{account_id}/ai-gateway/billing/topup/eligibility`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/billing/topup/eligibility`

Reports whether the account can top up: its payment methods and whether each can pay for a top-up, whether a manual top-up is available and its limits, and the auto top-up state. Advisory only: every top-up checks again.

Accepted token permissions (at least one required): `Billing Write`, `Billing Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-billing-get-topup-eligibility.path.account_id`; string, required) — Cloudflare account ID.

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/billing/topup/eligibility \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Eligibility read.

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
    "auto_topup": {
      "can_configure": true,
      "config": {
        "amount_cents": 5000,
        "threshold_cents": 500
      },
      "limits": {
        "amount_max_cents": 100000,
        "amount_min_cents": 1000,
        "threshold_min_cents": 500
      },
      "payment_method_id": "pm_123",
      "state": "active",
      "stopped_reason": "payment_declined"
    },
    "contract_version": 2,
    "evaluated_at": "2026-11-18T12:00:00.000Z",
    "manual_topup": {
      "available": true,
      "default_payment_method_id": "pm_123",
      "limits": {
        "currency": "USD",
        "max_cents": 100000,
        "min_cents": 1000
      }
    },
    "payment_methods": [
      {
        "brand": "visa",
        "exp_month": 12,
        "exp_year": 2030,
        "id": "pm_123",
        "is_default": true,
        "last4": "4242",
        "type": "card",
        "unusable_reason": "expired_card",
        "usable": true
      }
    ],
    "reason": "NONE",
    "status": "ready"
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

- `errors` (`aig-billing-get-topup-eligibility.response.200.errors`; array of object, required)
  - `code` (`aig-billing-get-topup-eligibility.response.200.errors.code`; number, required)
  - `message` (`aig-billing-get-topup-eligibility.response.200.errors.message`; string, required)
- `messages` (`aig-billing-get-topup-eligibility.response.200.messages`; array of object, required)
  - `code` (`aig-billing-get-topup-eligibility.response.200.messages.code`; number, required)
  - `message` (`aig-billing-get-topup-eligibility.response.200.messages.message`; string, required)
- `result` (`aig-billing-get-topup-eligibility.response.200.result`; object, required)
  - `auto_topup` (`aig-billing-get-topup-eligibility.response.200.result.auto_topup`; object, required) — Auto top-up state.
    - `can_configure` (`aig-billing-get-topup-eligibility.response.200.result.auto_topup.can_configure`; boolean, required) — Whether auto top-up can be set up or changed now.
    - `config` (`aig-billing-get-topup-eligibility.response.200.result.auto_topup.config`; object, required, nullable) — Configured threshold and amount. Null unless `state` is `active` or `needs_confirmation`.
      - `amount_cents` (`aig-billing-get-topup-eligibility.response.200.result.auto_topup.config.amount_cents`; integer, required) — Amount in cents that each auto top-up adds.
        - example: `5000`
      - `threshold_cents` (`aig-billing-get-topup-eligibility.response.200.result.auto_topup.config.threshold_cents`; integer, required) — Balance threshold in cents that triggers an auto top-up.
        - example: `500`
    - `limits` (`aig-billing-get-topup-eligibility.response.200.result.auto_topup.limits`; object, required) — Allowed auto top-up values.
      - `amount_max_cents` (`aig-billing-get-topup-eligibility.response.200.result.auto_topup.limits.amount_max_cents`; integer, required) — Maximum auto top-up amount in cents.
        - example: `100000`
      - `amount_min_cents` (`aig-billing-get-topup-eligibility.response.200.result.auto_topup.limits.amount_min_cents`; integer, required) — Minimum auto top-up amount in cents.
        - example: `1000`
      - `threshold_min_cents` (`aig-billing-get-topup-eligibility.response.200.result.auto_topup.limits.threshold_min_cents`; integer, required) — Minimum threshold in cents.
        - example: `500`
    - `payment_method_id` (`aig-billing-get-topup-eligibility.response.200.result.auto_topup.payment_method_id`; string, required, nullable) — Payment method auto top-up charges or, once stopped, the one it stopped on. Null when there is none to name.
      - example: `"pm_123"`
    - `state` (`aig-billing-get-topup-eligibility.response.200.result.auto_topup.state`; string, required) — `first_topup_required`: auto top-up can be set up after the first manual top-up. `not_configured`: auto top-up is off. `active`: auto top-up is on. `needs_confirmation`: auto top-up is on, but its card has to be confirmed or replaced. `stopped`: auto top-up was turned off; `stopped_reason` says why, when known.
      - one of `"first_topup_required"`, `"not_configured"`, `"active"`, `"needs_confirmation"`, `"stopped"` · example: `"active"`
    - `stopped_reason` (`aig-billing-get-topup-eligibility.response.200.result.auto_topup.stopped_reason`; string, optional) — Why auto top-up stopped. Present only when `state` is `stopped` and the reason is known.
      - one of `"payment_method_removed"`, `"payment_method_changed"`, `"expired_card"`, `"payment_method_not_supported"`, `"prepaid_card_not_supported"`, `"payment_declined"`, `"amount_out_of_range"` · example: `"payment_declined"`
  - `contract_version` (`aig-billing-get-topup-eligibility.response.200.result.contract_version`; number, required) — Response contract version. Always `2`.
    - one of `2` · example: `2`
  - `evaluated_at` (`aig-billing-get-topup-eligibility.response.200.result.evaluated_at`; string, required) — When eligibility was evaluated, as an ISO 8601 timestamp.
    - format: `date-time` · example: `"2026-11-18T12:00:00.000Z"`
  - `manual_topup` (`aig-billing-get-topup-eligibility.response.200.result.manual_topup`; object, required) — Manual top-up availability.
    - `available` (`aig-billing-get-topup-eligibility.response.200.result.manual_topup.available`; boolean, required) — Whether a manual top-up can be made now. True only when `status` is `ready`.
    - `default_payment_method_id` (`aig-billing-get-topup-eligibility.response.200.result.manual_topup.default_payment_method_id`; string, required, nullable) — Payment method to preselect: the default when it can pay, otherwise the first that can. Null when none can.
      - example: `"pm_123"`
    - `limits` (`aig-billing-get-topup-eligibility.response.200.result.manual_topup.limits`; object, required) — Allowed manual top-up amounts.
      - `currency` (`aig-billing-get-topup-eligibility.response.200.result.manual_topup.limits.currency`; string, required) — Currency of the amounts. Always `USD`.
        - one of `"USD"` · example: `"USD"`
      - `max_cents` (`aig-billing-get-topup-eligibility.response.200.result.manual_topup.limits.max_cents`; integer, required) — Maximum top-up amount in cents.
        - example: `100000`
      - `min_cents` (`aig-billing-get-topup-eligibility.response.200.result.manual_topup.limits.min_cents`; integer, required) — Minimum top-up amount in cents.
        - example: `1000`
  - `payment_methods` (`aig-billing-get-topup-eligibility.response.200.result.payment_methods`; array of object, required) — The account's payment methods, and whether each can pay for a top-up.
    - `id` (`aig-billing-get-topup-eligibility.response.200.result.payment_methods.id`; string, required) — Payment method identifier.
      - example: `"pm_123"`
    - `is_default` (`aig-billing-get-topup-eligibility.response.200.result.payment_methods.is_default`; boolean, required) — Whether this is the account's default payment method.
    - `type` (`aig-billing-get-topup-eligibility.response.200.result.payment_methods.type`; string, required) — Payment method type. A card saved in a wallet has the wallet type and its card details. `link` is a card saved with Link, which has card details, or a Link payment that no card funds, which has none.
      - one of `"card"`, `"apple_pay"`, `"google_pay"`, `"link"`, `"paypal"`, `"other"` · example: `"card"`
    - `usable` (`aig-billing-get-topup-eligibility.response.200.result.payment_methods.usable`; boolean, required) — Whether this payment method can pay for a top-up.
    - `brand` (`aig-billing-get-topup-eligibility.response.200.result.payment_methods.brand`; string, optional) — Card brand. Present for cards, including cards saved in a wallet.
      - example: `"visa"`
    - `exp_month` (`aig-billing-get-topup-eligibility.response.200.result.payment_methods.exp_month`; integer, optional) — Expiration month, 1 to 12. Present for cards, including cards saved in a wallet.
      - example: `12`
    - `exp_year` (`aig-billing-get-topup-eligibility.response.200.result.payment_methods.exp_year`; integer, optional) — Four-digit expiration year. Present for cards, including cards saved in a wallet.
      - example: `2030`
    - `last4` (`aig-billing-get-topup-eligibility.response.200.result.payment_methods.last4`; string, optional) — Last 4 digits. Present for cards, including cards saved in a wallet.
      - example: `"4242"`
    - `unusable_reason` (`aig-billing-get-topup-eligibility.response.200.result.payment_methods.unusable_reason`; string, optional) — Why this payment method can't pay for a top-up. Present only when `usable` is false.
      - one of `"payment_method_not_supported"`, `"expired_card"`, `"prepaid_card_not_supported"`, `"card_not_3ds_capable"` · example: `"expired_card"`
  - `reason` (`aig-billing-get-topup-eligibility.response.200.result.reason`; string, required) — What prevents a manual top-up, or `NONE`. `CONTRACT_BILLING`: the account is billed by contract. `ACCOUNT_RESTRICTED`: the account is restricted. `ELIGIBILITY_UNAVAILABLE`: eligibility could not be determined. `NO_ELIGIBLE_PAYMENT_METHOD`: no payment method can pay for a top-up. `DAILY_LIMIT_REACHED`: the account reached its daily top-up limit.
    - one of `"NONE"`, `"CONTRACT_BILLING"`, `"ACCOUNT_RESTRICTED"`, `"ELIGIBILITY_UNAVAILABLE"`, `"NO_ELIGIBLE_PAYMENT_METHOD"`, `"DAILY_LIMIT_REACHED"` · example: `"NONE"`
  - `status` (`aig-billing-get-topup-eligibility.response.200.result.status`; string, required) — `ready` when a manual top-up is available, `blocked` when `reason` prevents one, or `unavailable` when eligibility could not be determined and the request can be retried.
    - one of `"ready"`, `"blocked"`, `"unavailable"` · example: `"ready"`
- `success` (`aig-billing-get-topup-eligibility.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`aig-billing-get-topup-eligibility.response.200.result_info`; object, optional)
  - `has_more` (`aig-billing-get-topup-eligibility.response.200.result_info.has_more`; boolean, required)
  - `page` (`aig-billing-get-topup-eligibility.response.200.result_info.page`; number, required)
  - `per_page` (`aig-billing-get-topup-eligibility.response.200.result_info.per_page`; number, required)
  - `total_count` (`aig-billing-get-topup-eligibility.response.200.result_info.total_count`; number, required)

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

- `errors` (`aig-billing-get-topup-eligibility.response.400.errors`; array of object, required)
  - `code` (`aig-billing-get-topup-eligibility.response.400.errors.code`; number, required)
  - `message` (`aig-billing-get-topup-eligibility.response.400.errors.message`; string, required)
  - `action` (`aig-billing-get-topup-eligibility.response.400.errors.action`; string, optional)
    - one of `"contact_support"`, `"contact_bank"`, `"change_payment_method"`, `"update_payment_details"`, `"authenticate"`, `"retry_authentication"`, `"restart_card_setup"`, `"wait"`, `"retry_later"`
  - `reason` (`aig-billing-get-topup-eligibility.response.400.errors.reason`; string, optional)
    - one of `"no_default_card"`, `"payment_declined"`, `"issuer_declined"`, `"insufficient_funds"`, `"expired_card"`, `"incorrect_cvc"`, `"incorrect_postal_code"`, `"incorrect_address"`, `"incorrect_card_number"`, `"invalid_expiry"`, `"card_limit_exceeded"`, `"card_not_supported"`, `"currency_not_supported"`, `"prepaid_card_not_supported"`, `"payment_method_not_supported"`, `"authentication_required"`, `"authentication_failed"`, `"card_not_3ds_capable"`, `"card_setup_canceled"`, `"card_setup_processing"`, `"card_setup_incomplete"`, `"card_setup_not_started"`, `"payment_temporarily_unavailable"`
- `result` (`aig-billing-get-topup-eligibility.response.400.result`; object, required, nullable)
- `success` (`aig-billing-get-topup-eligibility.response.400.success`; boolean, required)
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

- `errors` (`aig-billing-get-topup-eligibility.response.403.errors`; array of object, required)
  - `code` (`aig-billing-get-topup-eligibility.response.403.errors.code`; number, required)
  - `message` (`aig-billing-get-topup-eligibility.response.403.errors.message`; string, required)
  - `action` (`aig-billing-get-topup-eligibility.response.403.errors.action`; string, optional)
    - one of `"contact_support"`, `"contact_bank"`, `"change_payment_method"`, `"update_payment_details"`, `"authenticate"`, `"retry_authentication"`, `"restart_card_setup"`, `"wait"`, `"retry_later"`
  - `reason` (`aig-billing-get-topup-eligibility.response.403.errors.reason`; string, optional)
    - one of `"no_default_card"`, `"payment_declined"`, `"issuer_declined"`, `"insufficient_funds"`, `"expired_card"`, `"incorrect_cvc"`, `"incorrect_postal_code"`, `"incorrect_address"`, `"incorrect_card_number"`, `"invalid_expiry"`, `"card_limit_exceeded"`, `"card_not_supported"`, `"currency_not_supported"`, `"prepaid_card_not_supported"`, `"payment_method_not_supported"`, `"authentication_required"`, `"authentication_failed"`, `"card_not_3ds_capable"`, `"card_setup_canceled"`, `"card_setup_processing"`, `"card_setup_incomplete"`, `"card_setup_not_started"`, `"payment_temporarily_unavailable"`
- `result` (`aig-billing-get-topup-eligibility.response.403.result`; object, required, nullable)
- `success` (`aig-billing-get-topup-eligibility.response.403.success`; boolean, required)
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

- `errors` (`aig-billing-get-topup-eligibility.response.404.errors`; array of object, required)
  - `code` (`aig-billing-get-topup-eligibility.response.404.errors.code`; number, required)
  - `message` (`aig-billing-get-topup-eligibility.response.404.errors.message`; string, required)
  - `action` (`aig-billing-get-topup-eligibility.response.404.errors.action`; string, optional)
    - one of `"contact_support"`, `"contact_bank"`, `"change_payment_method"`, `"update_payment_details"`, `"authenticate"`, `"retry_authentication"`, `"restart_card_setup"`, `"wait"`, `"retry_later"`
  - `reason` (`aig-billing-get-topup-eligibility.response.404.errors.reason`; string, optional)
    - one of `"no_default_card"`, `"payment_declined"`, `"issuer_declined"`, `"insufficient_funds"`, `"expired_card"`, `"incorrect_cvc"`, `"incorrect_postal_code"`, `"incorrect_address"`, `"incorrect_card_number"`, `"invalid_expiry"`, `"card_limit_exceeded"`, `"card_not_supported"`, `"currency_not_supported"`, `"prepaid_card_not_supported"`, `"payment_method_not_supported"`, `"authentication_required"`, `"authentication_failed"`, `"card_not_3ds_capable"`, `"card_setup_canceled"`, `"card_setup_processing"`, `"card_setup_incomplete"`, `"card_setup_not_started"`, `"payment_temporarily_unavailable"`
- `result` (`aig-billing-get-topup-eligibility.response.404.result`; object, required, nullable)
- `success` (`aig-billing-get-topup-eligibility.response.404.success`; boolean, required)
  - one of `false`

### 500

Eligibility couldn't be read, for example because the auto top-up configuration couldn't be read.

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

- `errors` (`aig-billing-get-topup-eligibility.response.500.errors`; array of object, required)
  - `code` (`aig-billing-get-topup-eligibility.response.500.errors.code`; number, required)
  - `message` (`aig-billing-get-topup-eligibility.response.500.errors.message`; string, required)
  - `action` (`aig-billing-get-topup-eligibility.response.500.errors.action`; string, optional)
    - one of `"contact_support"`, `"contact_bank"`, `"change_payment_method"`, `"update_payment_details"`, `"authenticate"`, `"retry_authentication"`, `"restart_card_setup"`, `"wait"`, `"retry_later"`
  - `reason` (`aig-billing-get-topup-eligibility.response.500.errors.reason`; string, optional)
    - one of `"no_default_card"`, `"payment_declined"`, `"issuer_declined"`, `"insufficient_funds"`, `"expired_card"`, `"incorrect_cvc"`, `"incorrect_postal_code"`, `"incorrect_address"`, `"incorrect_card_number"`, `"invalid_expiry"`, `"card_limit_exceeded"`, `"card_not_supported"`, `"currency_not_supported"`, `"prepaid_card_not_supported"`, `"payment_method_not_supported"`, `"authentication_required"`, `"authentication_failed"`, `"card_not_3ds_capable"`, `"card_setup_canceled"`, `"card_setup_processing"`, `"card_setup_incomplete"`, `"card_setup_not_started"`, `"payment_temporarily_unavailable"`
- `result` (`aig-billing-get-topup-eligibility.response.500.result`; object, required, nullable)
- `success` (`aig-billing-get-topup-eligibility.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/billing/topup/methods/get-eligibility/index.md
