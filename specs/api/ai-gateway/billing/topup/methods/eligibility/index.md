---
title: "Check top-up eligibility (deprecated)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Check top-up eligibility (deprecated)

> **Deprecated.**

Path: API Reference › AI Gateway › Billing › Topup

`POST /accounts/{account_id}/ai-gateway/billing/topup/eligibility`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/billing/topup/eligibility`

Deprecated: use GET /topup/eligibility, which reads the account's payment methods itself. Reports whether the account can make a manual top-up, given the payment methods in the request body. Advisory only: every top-up checks again.

Accepted token permissions (at least one required): `Billing Write`, `Billing Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-billing-topup-eligibility.path.account_id`; string, required) — Cloudflare account ID.

## Request body

- `contract_version` (`aig-billing-topup-eligibility.contract_version`; integer, optional) — Not accepted: any value answers 400. Read the current eligibility with GET /topup/eligibility.
- `payment_methods` (`aig-billing-topup-eligibility.payment_methods`; array of object, optional) — The account's payment methods. Omit it, or send an empty list, when there are none.
  - `default` (`aig-billing-topup-eligibility.payment_methods.default`; boolean, optional) — Whether this is the account default payment method.
    - example: `true`
  - `last_four` (`aig-billing-topup-eligibility.payment_methods.last_four`; string, optional) — Last 4 digits, for display copy only.
    - example: `"4242"`
  - `type` (`aig-billing-topup-eligibility.payment_methods.type`; string, optional) — Payment-method type. Absent or unrecognized is treated as non-card (does not error). Known values: PAYPAL, CREDIT_CARD, APPLE_PAY, GOOGLE_PAY, ACH_DIRECT_DEBIT, SEPA_DEBIT, CASHAPP, LINK, CRYPTO.
    - example: `"CREDIT_CARD"`

## Example request

```json
{
  "contract_version": 0,
  "payment_methods": [
    {
      "default": true,
      "last_four": "4242",
      "type": "CREDIT_CARD"
    }
  ]
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/billing/topup/eligibility \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

## Responses

### 200

Eligibility determined.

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
    "account_payment_method_state": "SUPPORTED_PRESENT",
    "aig_customer_state": "RESOLVED",
    "aig_default_payment_method_state": "MISSING",
    "display_payment_method": {
      "brand": "visa",
      "last4": "1234"
    },
    "eligible": false,
    "reason": "ACCOUNT_PAYMENT_METHOD_NOT_LINKED_TO_AIG",
    "recommended_action": "USE_EXISTING_CARD",
    "recoverable": true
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

- `errors` (`aig-billing-topup-eligibility.response.200.errors`; array of object, required)
  - `code` (`aig-billing-topup-eligibility.response.200.errors.code`; number, required)
  - `message` (`aig-billing-topup-eligibility.response.200.errors.message`; string, required)
- `messages` (`aig-billing-topup-eligibility.response.200.messages`; array of object, required)
  - `code` (`aig-billing-topup-eligibility.response.200.messages.code`; number, required)
  - `message` (`aig-billing-topup-eligibility.response.200.messages.message`; string, required)
- `result` (`aig-billing-topup-eligibility.response.200.result`; object, required)
  - `account_payment_method_state` (`aig-billing-topup-eligibility.response.200.result.account_payment_method_state`; string, required) — Account-level payment-method state derived from the provided list.
    - one of `"NONE"`, `"UNSUPPORTED_ONLY"`, `"SUPPORTED_PRESENT"`, `"UNKNOWN"` · example: `"SUPPORTED_PRESENT"`
  - `aig_customer_state` (`aig-billing-topup-eligibility.response.200.result.aig_customer_state`; string, required) — AI Gateway billing profile resolution outcome.
    - one of `"RESOLVED"`, `"RESOLUTION_FAILED"` · example: `"RESOLVED"`
  - `aig_default_payment_method_state` (`aig-billing-topup-eligibility.response.200.result.aig_default_payment_method_state`; string, required) — Whether AI Gateway billing has a default payment method.
    - one of `"PRESENT"`, `"MISSING"` · example: `"MISSING"`
  - `display_payment_method` (`aig-billing-topup-eligibility.response.200.result.display_payment_method`; object, required, nullable) — Card to reference in the UI, e.g. "use card ending 1234".
    - `last4` (`aig-billing-topup-eligibility.response.200.result.display_payment_method.last4`; string, required) — Last 4 digits of the card.
      - example: `"1234"`
    - `brand` (`aig-billing-topup-eligibility.response.200.result.display_payment_method.brand`; string, optional) — Card brand, when known.
      - example: `"visa"`
  - `eligible` (`aig-billing-topup-eligibility.response.200.result.eligible`; boolean, required) — True only when reason === ELIGIBLE.
    - example: `false`
  - `reason` (`aig-billing-topup-eligibility.response.200.result.reason`; string, required) — Canonical eligibility outcome for display and support triage.
    - one of `"ELIGIBLE"`, `"NO_ACCOUNT_PAYMENT_METHOD"`, `"UNSUPPORTED_ACCOUNT_PAYMENT_METHOD"`, `"ACCOUNT_PAYMENT_METHOD_NOT_DEFAULT"`, `"ACCOUNT_PAYMENT_METHOD_NOT_LINKED_TO_AIG"`, `"CONTRACT_BILLING_NOT_SELF_SERVE"`, `"AIG_CUSTOMER_RESOLUTION_FAILED"`, `"PENDING_3DS_AUTHENTICATION"`, `"PAYMENT_AUTHENTICATION_FAILED"` · example: `"ACCOUNT_PAYMENT_METHOD_NOT_LINKED_TO_AIG"`
  - `recommended_action` (`aig-billing-topup-eligibility.response.200.result.recommended_action`; string, required) — Machine-readable next step.
    - one of `"NONE"`, `"ADD_SUPPORTED_PAYMENT_METHOD"`, `"USE_EXISTING_CARD"`, `"SET_CARD_AS_DEFAULT"`, `"CONTACT_SUPPORT"`, `"RESUME_AUTHENTICATION"`, `"RETRY"` · example: `"USE_EXISTING_CARD"`
  - `recoverable` (`aig-billing-topup-eligibility.response.200.result.recoverable`; boolean, required) — Whether the customer can resolve this themselves (vs contact support).
    - example: `true`
- `success` (`aig-billing-topup-eligibility.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`aig-billing-topup-eligibility.response.200.result_info`; object, optional)
  - `has_more` (`aig-billing-topup-eligibility.response.200.result_info.has_more`; boolean, required)
  - `page` (`aig-billing-topup-eligibility.response.200.result_info.page`; number, required)
  - `per_page` (`aig-billing-topup-eligibility.response.200.result_info.per_page`; number, required)
  - `total_count` (`aig-billing-topup-eligibility.response.200.result_info.total_count`; number, required)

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

- `errors` (`aig-billing-topup-eligibility.response.400.errors`; array of object, required)
  - `code` (`aig-billing-topup-eligibility.response.400.errors.code`; number, required)
  - `message` (`aig-billing-topup-eligibility.response.400.errors.message`; string, required)
  - `action` (`aig-billing-topup-eligibility.response.400.errors.action`; string, optional)
    - one of `"contact_support"`, `"contact_bank"`, `"change_payment_method"`, `"update_payment_details"`, `"authenticate"`, `"retry_authentication"`, `"restart_card_setup"`, `"wait"`, `"retry_later"`
  - `reason` (`aig-billing-topup-eligibility.response.400.errors.reason`; string, optional)
    - one of `"no_default_card"`, `"payment_declined"`, `"issuer_declined"`, `"insufficient_funds"`, `"expired_card"`, `"incorrect_cvc"`, `"incorrect_postal_code"`, `"incorrect_address"`, `"incorrect_card_number"`, `"invalid_expiry"`, `"card_limit_exceeded"`, `"card_not_supported"`, `"currency_not_supported"`, `"prepaid_card_not_supported"`, `"payment_method_not_supported"`, `"authentication_required"`, `"authentication_failed"`, `"card_not_3ds_capable"`, `"card_setup_canceled"`, `"card_setup_processing"`, `"card_setup_incomplete"`, `"card_setup_not_started"`, `"payment_temporarily_unavailable"`
- `result` (`aig-billing-topup-eligibility.response.400.result`; object, required, nullable)
- `success` (`aig-billing-topup-eligibility.response.400.success`; boolean, required)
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

- `errors` (`aig-billing-topup-eligibility.response.403.errors`; array of object, required)
  - `code` (`aig-billing-topup-eligibility.response.403.errors.code`; number, required)
  - `message` (`aig-billing-topup-eligibility.response.403.errors.message`; string, required)
  - `action` (`aig-billing-topup-eligibility.response.403.errors.action`; string, optional)
    - one of `"contact_support"`, `"contact_bank"`, `"change_payment_method"`, `"update_payment_details"`, `"authenticate"`, `"retry_authentication"`, `"restart_card_setup"`, `"wait"`, `"retry_later"`
  - `reason` (`aig-billing-topup-eligibility.response.403.errors.reason`; string, optional)
    - one of `"no_default_card"`, `"payment_declined"`, `"issuer_declined"`, `"insufficient_funds"`, `"expired_card"`, `"incorrect_cvc"`, `"incorrect_postal_code"`, `"incorrect_address"`, `"incorrect_card_number"`, `"invalid_expiry"`, `"card_limit_exceeded"`, `"card_not_supported"`, `"currency_not_supported"`, `"prepaid_card_not_supported"`, `"payment_method_not_supported"`, `"authentication_required"`, `"authentication_failed"`, `"card_not_3ds_capable"`, `"card_setup_canceled"`, `"card_setup_processing"`, `"card_setup_incomplete"`, `"card_setup_not_started"`, `"payment_temporarily_unavailable"`
- `result` (`aig-billing-topup-eligibility.response.403.result`; object, required, nullable)
- `success` (`aig-billing-topup-eligibility.response.403.success`; boolean, required)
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

- `errors` (`aig-billing-topup-eligibility.response.404.errors`; array of object, required)
  - `code` (`aig-billing-topup-eligibility.response.404.errors.code`; number, required)
  - `message` (`aig-billing-topup-eligibility.response.404.errors.message`; string, required)
  - `action` (`aig-billing-topup-eligibility.response.404.errors.action`; string, optional)
    - one of `"contact_support"`, `"contact_bank"`, `"change_payment_method"`, `"update_payment_details"`, `"authenticate"`, `"retry_authentication"`, `"restart_card_setup"`, `"wait"`, `"retry_later"`
  - `reason` (`aig-billing-topup-eligibility.response.404.errors.reason`; string, optional)
    - one of `"no_default_card"`, `"payment_declined"`, `"issuer_declined"`, `"insufficient_funds"`, `"expired_card"`, `"incorrect_cvc"`, `"incorrect_postal_code"`, `"incorrect_address"`, `"incorrect_card_number"`, `"invalid_expiry"`, `"card_limit_exceeded"`, `"card_not_supported"`, `"currency_not_supported"`, `"prepaid_card_not_supported"`, `"payment_method_not_supported"`, `"authentication_required"`, `"authentication_failed"`, `"card_not_3ds_capable"`, `"card_setup_canceled"`, `"card_setup_processing"`, `"card_setup_incomplete"`, `"card_setup_not_started"`, `"payment_temporarily_unavailable"`
- `result` (`aig-billing-topup-eligibility.response.404.result`; object, required, nullable)
- `success` (`aig-billing-topup-eligibility.response.404.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/billing/topup/methods/eligibility/index.md
