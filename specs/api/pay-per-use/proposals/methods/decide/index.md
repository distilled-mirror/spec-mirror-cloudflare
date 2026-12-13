---
title: "Decide a pay-per-use price proposal"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Decide a pay-per-use price proposal

Path: API Reference › Pay Per Use › Proposals

`POST /accounts/{account_id}/pay-per-use/proposals`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/pay-per-use/proposals`

Accepts or rejects the pending pay-per-use price proposal identified by price_id in the request body. Acceptance requires an enabled operator with a verified name, and an enabled publisher zone; rejection remains available for cleanup.

Accepted token permissions (at least one required): `Account Settings Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`pay-per-crawl.postPPUProposalDecision.path.account_id`; string, required) — account id

## Request body

_Required._

Pay-per-use operator proposal decision

- `action` (`pay-per-crawl.postPPUProposalDecision.action`; string, required)
  - one of `"accept"`, `"reject"`
- `price_id` (`pay-per-crawl.postPPUProposalDecision.price_id`; integer, required) — Pending pay-per-use price id returned in the operator proposal queue.
  - format: `int64` · minimum: `1`

## Example request

```json
{
  "action": "accept",
  "price_id": 1
}
```

## Code samples

### cf CLI

```cf
cf pay-per-use proposals decide \
    --action <action> \
    --price-id <price-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/pay-per-use/proposals \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"action":"accept","price_id":0}'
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
    "created_at": "2019-08-24T14:15:22Z",
    "effective_at": "2019-08-24T14:15:22Z",
    "expires_at": "2019-08-24T14:15:22Z",
    "price_usd_microcents": 0,
    "status": "proposed"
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

- `errors` (`pay-per-crawl.postPPUProposalDecision.response.200.errors`; array of object, optional)
  - `code` (`pay-per-crawl.postPPUProposalDecision.response.200.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.postPPUProposalDecision.response.200.errors.documentation_url`; string, optional)
  - `error_chain` (`pay-per-crawl.postPPUProposalDecision.response.200.errors.error_chain`; array of object, optional)
    - `code` (`pay-per-crawl.postPPUProposalDecision.response.200.errors.error_chain.code`; integer, optional)
    - `documentation_url` (`pay-per-crawl.postPPUProposalDecision.response.200.errors.error_chain.documentation_url`; string, optional)
    - `error_chain` (`pay-per-crawl.postPPUProposalDecision.response.200.errors.error_chain.error_chain`; array of pay-per-crawl\_Msg, optional)
    - `message` (`pay-per-crawl.postPPUProposalDecision.response.200.errors.error_chain.message`; string, optional)
    - `meta` (`pay-per-crawl.postPPUProposalDecision.response.200.errors.error_chain.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
    - `source` (`pay-per-crawl.postPPUProposalDecision.response.200.errors.error_chain.source`; object, optional)
      - `parameter` (`pay-per-crawl.postPPUProposalDecision.response.200.errors.error_chain.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
      - `parameter_value_index` (`pay-per-crawl.postPPUProposalDecision.response.200.errors.error_chain.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
      - `pointer` (`pay-per-crawl.postPPUProposalDecision.response.200.errors.error_chain.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
  - `message` (`pay-per-crawl.postPPUProposalDecision.response.200.errors.message`; string, optional)
  - `meta` (`pay-per-crawl.postPPUProposalDecision.response.200.errors.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
  - `source` (`pay-per-crawl.postPPUProposalDecision.response.200.errors.source`; object, optional)
    - `parameter` (`pay-per-crawl.postPPUProposalDecision.response.200.errors.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
    - `parameter_value_index` (`pay-per-crawl.postPPUProposalDecision.response.200.errors.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
    - `pointer` (`pay-per-crawl.postPPUProposalDecision.response.200.errors.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
- `messages` (`pay-per-crawl.postPPUProposalDecision.response.200.messages`; array of object, optional)
  - `code` (`pay-per-crawl.postPPUProposalDecision.response.200.messages.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.postPPUProposalDecision.response.200.messages.documentation_url`; string, optional)
  - `error_chain` (`pay-per-crawl.postPPUProposalDecision.response.200.messages.error_chain`; array of object, optional)
    - `code` (`pay-per-crawl.postPPUProposalDecision.response.200.messages.error_chain.code`; integer, optional)
    - `documentation_url` (`pay-per-crawl.postPPUProposalDecision.response.200.messages.error_chain.documentation_url`; string, optional)
    - `error_chain` (`pay-per-crawl.postPPUProposalDecision.response.200.messages.error_chain.error_chain`; array of pay-per-crawl\_Msg, optional)
    - `message` (`pay-per-crawl.postPPUProposalDecision.response.200.messages.error_chain.message`; string, optional)
    - `meta` (`pay-per-crawl.postPPUProposalDecision.response.200.messages.error_chain.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
    - `source` (`pay-per-crawl.postPPUProposalDecision.response.200.messages.error_chain.source`; object, optional)
      - `parameter` (`pay-per-crawl.postPPUProposalDecision.response.200.messages.error_chain.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
      - `parameter_value_index` (`pay-per-crawl.postPPUProposalDecision.response.200.messages.error_chain.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
      - `pointer` (`pay-per-crawl.postPPUProposalDecision.response.200.messages.error_chain.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
  - `message` (`pay-per-crawl.postPPUProposalDecision.response.200.messages.message`; string, optional)
  - `meta` (`pay-per-crawl.postPPUProposalDecision.response.200.messages.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
  - `source` (`pay-per-crawl.postPPUProposalDecision.response.200.messages.source`; object, optional)
    - `parameter` (`pay-per-crawl.postPPUProposalDecision.response.200.messages.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
    - `parameter_value_index` (`pay-per-crawl.postPPUProposalDecision.response.200.messages.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
    - `pointer` (`pay-per-crawl.postPPUProposalDecision.response.200.messages.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
- `result` (`pay-per-crawl.postPPUProposalDecision.response.200.result`; object, optional, nullable)
  - `created_at` (`pay-per-crawl.postPPUProposalDecision.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `price_usd_microcents` (`pay-per-crawl.postPPUProposalDecision.response.200.result.price_usd_microcents`; integer, required) — Price of one use in microcents. 1 USD = 100,000,000 microcents.
  - `status` (`pay-per-crawl.postPPUProposalDecision.response.200.result.status`; string, required)
    - one of `"proposed"`, `"accepted"`, `"rejected"`
  - `effective_at` (`pay-per-crawl.postPPUProposalDecision.response.200.result.effective_at`; string, optional, nullable) — The first accepted price is effective from the start of the current UTC day. A replacement becomes effective at the start of the next UTC day.
    - format: `date-time`
  - `expires_at` (`pay-per-crawl.postPPUProposalDecision.response.200.result.expires_at`; string, optional, nullable) — The exclusive per-agreement expiration timestamp. Publisher opt-out schedules it for the start of the next UTC month. When an active price is replaced, the previous price expires at the start of the next UTC day as the replacement becomes effective. Zone-wide grace is represented by the zone configuration expires_at instead.
    - format: `date-time`
- `result_info` (`pay-per-crawl.postPPUProposalDecision.response.200.result_info`; object, optional)
  - `count` (`pay-per-crawl.postPPUProposalDecision.response.200.result_info.count`; integer, optional)
  - `page` (`pay-per-crawl.postPPUProposalDecision.response.200.result_info.page`; integer, optional)
  - `per_page` (`pay-per-crawl.postPPUProposalDecision.response.200.result_info.per_page`; integer, optional)
  - `total_count` (`pay-per-crawl.postPPUProposalDecision.response.200.result_info.total_count`; integer, optional)
  - `total_pages` (`pay-per-crawl.postPPUProposalDecision.response.200.result_info.total_pages`; integer, optional) — TotalPages is a pointer so that if TotalPages == 0 we return that there are indeed 0 pages. omitempty would have removed the field otherwise. This is important as a customer may be relying on always reading this property and it should not be absent just because it is 0, only absent if a value is never provided.
- `success` (`pay-per-crawl.postPPUProposalDecision.response.200.success`; boolean, optional)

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

- `errors` (`pay-per-crawl.postPPUProposalDecision.response.400.errors`; array of object, optional)
  - `code` (`pay-per-crawl.postPPUProposalDecision.response.400.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.postPPUProposalDecision.response.400.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.postPPUProposalDecision.response.400.errors.error`; string, optional)
  - `source` (`pay-per-crawl.postPPUProposalDecision.response.400.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.postPPUProposalDecision.response.400.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.postPPUProposalDecision.response.400.result`; object, optional, nullable)
- `success` (`pay-per-crawl.postPPUProposalDecision.response.400.success`; boolean, optional)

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

- `errors` (`pay-per-crawl.postPPUProposalDecision.response.403.errors`; array of object, optional)
  - `code` (`pay-per-crawl.postPPUProposalDecision.response.403.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.postPPUProposalDecision.response.403.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.postPPUProposalDecision.response.403.errors.error`; string, optional)
  - `source` (`pay-per-crawl.postPPUProposalDecision.response.403.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.postPPUProposalDecision.response.403.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.postPPUProposalDecision.response.403.result`; object, optional, nullable)
- `success` (`pay-per-crawl.postPPUProposalDecision.response.403.success`; boolean, optional)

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

- `errors` (`pay-per-crawl.postPPUProposalDecision.response.404.errors`; array of object, optional)
  - `code` (`pay-per-crawl.postPPUProposalDecision.response.404.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.postPPUProposalDecision.response.404.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.postPPUProposalDecision.response.404.errors.error`; string, optional)
  - `source` (`pay-per-crawl.postPPUProposalDecision.response.404.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.postPPUProposalDecision.response.404.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.postPPUProposalDecision.response.404.result`; object, optional, nullable)
- `success` (`pay-per-crawl.postPPUProposalDecision.response.404.success`; boolean, optional)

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

- `errors` (`pay-per-crawl.postPPUProposalDecision.response.409.errors`; array of object, optional)
  - `code` (`pay-per-crawl.postPPUProposalDecision.response.409.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.postPPUProposalDecision.response.409.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.postPPUProposalDecision.response.409.errors.error`; string, optional)
  - `source` (`pay-per-crawl.postPPUProposalDecision.response.409.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.postPPUProposalDecision.response.409.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.postPPUProposalDecision.response.409.result`; object, optional, nullable)
- `success` (`pay-per-crawl.postPPUProposalDecision.response.409.success`; boolean, optional)


Source: https://docs.cf-api-docs.workers.dev/api/pay-per-use/proposals/methods/decide/index.md
