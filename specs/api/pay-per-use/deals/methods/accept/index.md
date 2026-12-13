---
title: "Act on a pay-per-use deal"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Act on a pay-per-use deal

Path: API Reference › Pay Per Use › Deals

`POST /accounts/{account_id}/pay-per-use/deals/{deal_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/pay-per-use/deals/{deal_id}`

Accepts a deal that awaits the requesting publisher. The account must hold the publisher entitlement and be the account attached to the deal's publisher. Acceptance atomically accepts the deal and every price agreement at the same effective date.

Accepted token permissions (at least one required): `Account Settings Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`pay-per-crawl.postPPUDealAction.path.account_id`; string, required) — account id
- `deal_id` (`pay-per-crawl.postPPUDealAction.path.deal_id`; string, required) — Stable pay-per-use deal identifier.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$`

## Request body

_Required._

Pay-per-use deal action

- `action` (`pay-per-crawl.postPPUDealAction.action`; string, required) — Publisher decision to accept the deal and all of its price agreements.
  - one of `"accept"`

## Example request

```json
{
  "action": "accept"
}
```

## Code samples

### cf CLI

```cf
cf pay-per-use deals accept <deal-id> \
    --action <action>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/pay-per-use/deals/$DEAL_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"action":"accept"}'
```

## Responses

### 200

OK

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "documentation_url": "string",
      "error_chain": [
        {
          "code": 0,
          "documentation_url": "string",
          "error_chain": [],
          "message": "string",
          "meta": {},
          "source": {
            "parameter": "string",
            "parameter_value_index": 0,
            "pointer": [
              "string"
            ]
          }
        }
      ],
      "message": "string",
      "meta": {},
      "source": {
        "parameter": "string",
        "parameter_value_index": 0,
        "pointer": [
          "string"
        ]
      }
    }
  ],
  "messages": [
    {
      "code": 0,
      "documentation_url": "string",
      "error_chain": [
        {
          "code": 0,
          "documentation_url": "string",
          "error_chain": [],
          "message": "string",
          "meta": {},
          "source": {
            "parameter": "string",
            "parameter_value_index": 0,
            "pointer": [
              "string"
            ]
          }
        }
      ],
      "message": "string",
      "meta": {},
      "source": {
        "parameter": "string",
        "parameter_value_index": 0,
        "pointer": [
          "string"
        ]
      }
    }
  ],
  "result": {
    "buyer_id": "string",
    "buyer_name": "string",
    "cf_percentage_cut": 100,
    "created_at": "2019-08-24T14:15:22Z",
    "effective_at": "2019-08-24T14:15:22Z",
    "expires_at": "2019-08-24T14:15:22Z",
    "id": "string",
    "labels": [
      "string"
    ],
    "non_billable_since": "2019-08-24T14:15:22Z",
    "prices": [
      {
        "agreement_id": "string",
        "description": "string",
        "effective_at": "2019-08-24T14:15:22Z",
        "expires_at": "2019-08-24T14:15:22Z",
        "labels": [
          "string"
        ],
        "price_usd_microcents": 100000,
        "status": "proposed",
        "suggested_unit": "string"
      }
    ],
    "proposer": "buyer",
    "publisher_id": "string",
    "publisher_name": "string",
    "status": "awaiting_cf"
  },
  "result_info": {
    "count": 0,
    "page": 0,
    "per_page": 0,
    "total_count": 0,
    "total_pages": 0
  },
  "success": true
}
```

- `errors` (`pay-per-crawl.postPPUDealAction.response.200.errors`; array of object, optional)
  - `code` (`pay-per-crawl.postPPUDealAction.response.200.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.postPPUDealAction.response.200.errors.documentation_url`; string, optional)
  - `error_chain` (`pay-per-crawl.postPPUDealAction.response.200.errors.error_chain`; array of object, optional)
    - `code` (`pay-per-crawl.postPPUDealAction.response.200.errors.error_chain.code`; integer, optional)
    - `documentation_url` (`pay-per-crawl.postPPUDealAction.response.200.errors.error_chain.documentation_url`; string, optional)
    - `error_chain` (`pay-per-crawl.postPPUDealAction.response.200.errors.error_chain.error_chain`; array of pay-per-crawl\_Msg, optional)
    - `message` (`pay-per-crawl.postPPUDealAction.response.200.errors.error_chain.message`; string, optional)
    - `meta` (`pay-per-crawl.postPPUDealAction.response.200.errors.error_chain.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
    - `source` (`pay-per-crawl.postPPUDealAction.response.200.errors.error_chain.source`; object, optional)
      - `parameter` (`pay-per-crawl.postPPUDealAction.response.200.errors.error_chain.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
      - `parameter_value_index` (`pay-per-crawl.postPPUDealAction.response.200.errors.error_chain.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
      - `pointer` (`pay-per-crawl.postPPUDealAction.response.200.errors.error_chain.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
  - `message` (`pay-per-crawl.postPPUDealAction.response.200.errors.message`; string, optional)
  - `meta` (`pay-per-crawl.postPPUDealAction.response.200.errors.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
  - `source` (`pay-per-crawl.postPPUDealAction.response.200.errors.source`; object, optional)
    - `parameter` (`pay-per-crawl.postPPUDealAction.response.200.errors.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
    - `parameter_value_index` (`pay-per-crawl.postPPUDealAction.response.200.errors.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
    - `pointer` (`pay-per-crawl.postPPUDealAction.response.200.errors.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
- `messages` (`pay-per-crawl.postPPUDealAction.response.200.messages`; array of object, optional)
  - `code` (`pay-per-crawl.postPPUDealAction.response.200.messages.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.postPPUDealAction.response.200.messages.documentation_url`; string, optional)
  - `error_chain` (`pay-per-crawl.postPPUDealAction.response.200.messages.error_chain`; array of object, optional)
    - `code` (`pay-per-crawl.postPPUDealAction.response.200.messages.error_chain.code`; integer, optional)
    - `documentation_url` (`pay-per-crawl.postPPUDealAction.response.200.messages.error_chain.documentation_url`; string, optional)
    - `error_chain` (`pay-per-crawl.postPPUDealAction.response.200.messages.error_chain.error_chain`; array of pay-per-crawl\_Msg, optional)
    - `message` (`pay-per-crawl.postPPUDealAction.response.200.messages.error_chain.message`; string, optional)
    - `meta` (`pay-per-crawl.postPPUDealAction.response.200.messages.error_chain.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
    - `source` (`pay-per-crawl.postPPUDealAction.response.200.messages.error_chain.source`; object, optional)
      - `parameter` (`pay-per-crawl.postPPUDealAction.response.200.messages.error_chain.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
      - `parameter_value_index` (`pay-per-crawl.postPPUDealAction.response.200.messages.error_chain.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
      - `pointer` (`pay-per-crawl.postPPUDealAction.response.200.messages.error_chain.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
  - `message` (`pay-per-crawl.postPPUDealAction.response.200.messages.message`; string, optional)
  - `meta` (`pay-per-crawl.postPPUDealAction.response.200.messages.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
  - `source` (`pay-per-crawl.postPPUDealAction.response.200.messages.source`; object, optional)
    - `parameter` (`pay-per-crawl.postPPUDealAction.response.200.messages.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
    - `parameter_value_index` (`pay-per-crawl.postPPUDealAction.response.200.messages.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
    - `pointer` (`pay-per-crawl.postPPUDealAction.response.200.messages.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
- `result` (`pay-per-crawl.postPPUDealAction.response.200.result`; object, optional) — What a buyer and a publisher agree on. It groups price agreements, which each have a status and a window of their own. Both parties see the same deal, except that cf_percentage_cut is shown only to the publisher.
  - `buyer_id` (`pay-per-crawl.postPPUDealAction.response.200.result.buyer_id`; string, required) — Identifier of the buyer.
    - pattern: `^[0-9a-f]{32}$`
  - `buyer_name` (`pay-per-crawl.postPPUDealAction.response.200.result.buyer_name`; string, required) — Display name of the buyer. Empty while the buyer has not chosen one.
  - `created_at` (`pay-per-crawl.postPPUDealAction.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `effective_at` (`pay-per-crawl.postPPUDealAction.response.200.result.effective_at`; string, required, nullable) — Start of the window the accepted deal licenses the buyer in, at the start of a UTC day. Null when the deal licenses nothing, such as before it is accepted or while the publisher cannot be paid.
    - format: `date-time`
  - `expires_at` (`pay-per-crawl.postPPUDealAction.response.200.result.expires_at`; string, required, nullable) — Exclusive end of the window the accepted deal licenses the buyer in, at the start of a UTC day. It is set when the deal is cancelled, and the deal stays active until then. Once the publisher is disabled it is no later than the end of the publisher's grace period. Null when the window has no end or the deal licenses nothing.
    - format: `date-time`
  - `id` (`pay-per-crawl.postPPUDealAction.response.200.result.id`; string, required) — Stable pay-per-use deal identifier.
    - pattern: `^[0-9a-f]{32}$`
  - `labels` (`pay-per-crawl.postPPUDealAction.response.200.result.labels`; array of string, required) — Labels that describe the deal, in the order they were proposed. Once Cloudflare edits them, they are listed sorted by slug.
    - maxLength: `64` · pattern: `^[a-z][a-z0-9_.-]{0,63}$`
  - `non_billable_since` (`pay-per-crawl.postPPUDealAction.response.200.result.non_billable_since`; string, required, nullable) — When Cloudflare marked the deal non-billable, such as a test deal. Null for a billable deal. Set by Cloudflare only, while the deal awaits Cloudflare.
    - format: `date-time`
  - `prices` (`pay-per-crawl.postPPUDealAction.response.200.result.prices`; array of object, required) — The deal's price agreements, in the order they were proposed.
    - `agreement_id` (`pay-per-crawl.postPPUDealAction.response.200.result.prices.agreement_id`; string, required) — Stable identifier of the price agreement, which usage reports name.
      - pattern: `^[0-9a-f]{32}$`
    - `description` (`pay-per-crawl.postPPUDealAction.response.200.result.prices.description`; string, required, nullable) — What the suggested unit is. Null for a price agreement without a suggested unit.
      - maxLength: `255` · minLength: `1`
    - `effective_at` (`pay-per-crawl.postPPUDealAction.response.200.result.prices.effective_at`; string, required, nullable) — Start of the window usage is charged against the price agreement in, the later of the day it and its deal took effect, at the start of a UTC day. Null while it charges nothing, such as before it and its deal are both accepted or while the publisher cannot be paid.
      - format: `date-time`
    - `expires_at` (`pay-per-crawl.postPPUDealAction.response.200.result.prices.expires_at`; string, required, nullable) — Exclusive end of that window, at the start of a UTC day, the earliest of the price agreement's own expiry, its deal's and the end of a disabled publisher's grace period. It is set when the price agreement or its deal is cancelled, and usage is charged until then. Null when the window has no end or the price agreement charges nothing.
      - format: `date-time`
    - `labels` (`pay-per-crawl.postPPUDealAction.response.200.result.prices.labels`; array of string, required) — Labels that say what the price agreement prices, such as its content type and its unit, in the order they were proposed. Empty when only a suggested unit says it.
      - maxLength: `64` · pattern: `^[a-z][a-z0-9_.-]{0,63}$`
    - `price_usd_microcents` (`pay-per-crawl.postPPUDealAction.response.200.result.prices.price_usd_microcents`; integer, required, nullable) — Price of one unit in USD microcents. A usage report line is charged it for each unit it reports. Null while the price agreement is not accepted and has no price yet.
      - format: `int64` · maximum: `999999900000` · minimum: `100000`
    - `status` (`pay-per-crawl.postPPUDealAction.response.200.result.prices.status`; string, required) — A price agreement is proposed, accepted or rejected on its own. Usage is charged against it only while it and its deal are both accepted.
      - one of `"proposed"`, `"accepted"`, `"rejected"`
    - `suggested_unit` (`pay-per-crawl.postPPUDealAction.response.200.result.prices.suggested_unit`; string, required, nullable) — The unit the buyer suggested for the price agreement, when no label names it. Null when it suggested none.
      - maxLength: `64` · pattern: `^[a-z][a-z0-9_]{0,63}$`
  - `proposer` (`pay-per-crawl.postPPUDealAction.response.200.result.proposer`; string, required) — The party that proposed the deal. Only buyers propose deals today.
    - one of `"buyer"`, `"publisher"`
  - `publisher_id` (`pay-per-crawl.postPPUDealAction.response.200.result.publisher_id`; string, required) — Identifier of the publisher.
    - pattern: `^[0-9a-f]{32}$`
  - `publisher_name` (`pay-per-crawl.postPPUDealAction.response.200.result.publisher_name`; string, required) — Display name of the publisher.
  - `status` (`pay-per-crawl.postPPUDealAction.response.200.result.status`; string, required) — A deal is awaiting_cf until Cloudflare approves it, and then awaiting_pub until the publisher accepts it, which makes it accepted. Cloudflare's rejection makes it rejected_cf. The publisher's refusal makes it rejected_pub, which Cloudflare also records for it once the deal awaits the publisher. A decision is final. A deal is accepted only once all of its price agreements are.
    - one of `"awaiting_cf"`, `"awaiting_pub"`, `"accepted"`, `"rejected_cf"`, `"rejected_pub"`
  - `cf_percentage_cut` (`pay-per-crawl.postPPUDealAction.response.200.result.cf_percentage_cut`; integer, optional) — Percentage Cloudflare keeps from each price agreement's gross amount. It is 0 by default, so the publisher receives the full gross until Cloudflare sets a rate. Set by Cloudflare only, while the deal is open. Omitted for buyers, because it does not change what they pay.
    - maximum: `100` · minimum: `0`
- `result_info` (`pay-per-crawl.postPPUDealAction.response.200.result_info`; object, optional)
  - `count` (`pay-per-crawl.postPPUDealAction.response.200.result_info.count`; integer, optional)
  - `page` (`pay-per-crawl.postPPUDealAction.response.200.result_info.page`; integer, optional)
  - `per_page` (`pay-per-crawl.postPPUDealAction.response.200.result_info.per_page`; integer, optional)
  - `total_count` (`pay-per-crawl.postPPUDealAction.response.200.result_info.total_count`; integer, optional)
  - `total_pages` (`pay-per-crawl.postPPUDealAction.response.200.result_info.total_pages`; integer, optional) — TotalPages is a pointer so that if TotalPages == 0 we return that there are indeed 0 pages. omitempty would have removed the field otherwise. This is important as a customer may be relying on always reading this property and it should not be absent just because it is 0, only absent if a value is never provided.
- `success` (`pay-per-crawl.postPPUDealAction.response.200.success`; boolean, optional)

### 400

Bad Request

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "documentation_url": "string",
      "error": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`pay-per-crawl.postPPUDealAction.response.400.errors`; array of object, optional)
  - `code` (`pay-per-crawl.postPPUDealAction.response.400.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.postPPUDealAction.response.400.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.postPPUDealAction.response.400.errors.error`; string, optional)
  - `source` (`pay-per-crawl.postPPUDealAction.response.400.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.postPPUDealAction.response.400.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.postPPUDealAction.response.400.result`; object, optional, nullable)
- `success` (`pay-per-crawl.postPPUDealAction.response.400.success`; boolean, optional)

### 403

Forbidden

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "documentation_url": "string",
      "error": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`pay-per-crawl.postPPUDealAction.response.403.errors`; array of object, optional)
  - `code` (`pay-per-crawl.postPPUDealAction.response.403.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.postPPUDealAction.response.403.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.postPPUDealAction.response.403.errors.error`; string, optional)
  - `source` (`pay-per-crawl.postPPUDealAction.response.403.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.postPPUDealAction.response.403.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.postPPUDealAction.response.403.result`; object, optional, nullable)
- `success` (`pay-per-crawl.postPPUDealAction.response.403.success`; boolean, optional)

### 404

Not Found

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "documentation_url": "string",
      "error": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`pay-per-crawl.postPPUDealAction.response.404.errors`; array of object, optional)
  - `code` (`pay-per-crawl.postPPUDealAction.response.404.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.postPPUDealAction.response.404.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.postPPUDealAction.response.404.errors.error`; string, optional)
  - `source` (`pay-per-crawl.postPPUDealAction.response.404.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.postPPUDealAction.response.404.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.postPPUDealAction.response.404.result`; object, optional, nullable)
- `success` (`pay-per-crawl.postPPUDealAction.response.404.success`; boolean, optional)

### 409

Conflict

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "documentation_url": "string",
      "error": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`pay-per-crawl.postPPUDealAction.response.409.errors`; array of object, optional)
  - `code` (`pay-per-crawl.postPPUDealAction.response.409.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.postPPUDealAction.response.409.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.postPPUDealAction.response.409.errors.error`; string, optional)
  - `source` (`pay-per-crawl.postPPUDealAction.response.409.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.postPPUDealAction.response.409.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.postPPUDealAction.response.409.result`; object, optional, nullable)
- `success` (`pay-per-crawl.postPPUDealAction.response.409.success`; boolean, optional)


Source: https://docs.cf-api-docs.workers.dev/api/pay-per-use/deals/methods/accept/index.md
